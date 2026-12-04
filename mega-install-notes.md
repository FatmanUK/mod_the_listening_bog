# Mega-Install.md

I've gone with the GEEKOM A9 Mega 128 GB option. Sounds like Ubuntu 24.04 LTS is the best OS choice.

---

Yes. For this machine and its intended role, I would standardise on:

> **Ubuntu Server 24.04.5 LTS with the 24.04 HWE kernel**

Not merely “some Ubuntu 24.04 ISO found lurking on a mirror.” The kernel detail matters.

AMD’s current ROCm 10.2 compatibility matrix explicitly includes the **Ryzen AI Max 300 series, Radeon 8060S and Ubuntu 24.04.5 with its HWE 7.0 kernel**. AMD expects the inbox Ubuntu `amdgpu` kernel driver for this APU generation. [rocm.docs.amd.com](https://rocm.docs.amd.com/en/docs-10.2.0/compatibility/compatibility-matrix.html)

Ubuntu Server installations default to the older GA kernel line, currently based on 6.8, rather than automatically tracking HWE. That GA kernel is too old for AMD’s documented Ryzen AI Max compute requirements. AMD requires Ubuntu HWE kernel `6.17.0-19.19~24.04.2` or later, or a sufficiently recent OEM kernel. The 24.04.5 HWE 7.0 kernel comfortably clears that requirement. [documentation.ubuntu.com](https://documentation.ubuntu.com/kernel/reference/hwe-kernels/?utm_source=chatgpt.com)

After installation, I would therefore do this before touching ROCm or Kubernetes:

```bash
sudo apt update
sudo apt full-upgrade

sudo apt install --install-recommends \
  linux-generic-hwe-24.04

sudo reboot
```

Then verify the running kernel:

```bash
uname -r
apt-cache policy linux-generic-hwe-24.04
```

You should be on the HWE kernel track, not `6.8.x-generic`. Canonical documents `linux-generic-hwe-24.04` as the supported way to place Ubuntu Server on that track. [documentation.ubuntu.com](https://documentation.ubuntu.com/kernel/reference/hwe-kernels/?utm_source=chatgpt.com)

I would use the following installation order:

1. **Boot the supplied Windows installation once.** Apply GEEKOM firmware and BIOS updates, record BIOS settings, and preserve any recovery information.
2. **Install Ubuntu Server 24.04.5 LTS.** Use Desktop only if the A9 Mega will also have a locally attached graphical workstation role.
3. **Install and verify the HWE kernel.**
4. **Validate the hardware before ROCm:** both Ethernet interfaces, NVMe storage, temperatures, fan behaviour, rebooting and recovery after power loss.
5. **Install pinned ROCm user-space packages.** Keep Ubuntu’s inbox `amdgpu` driver rather than casually adding an unrelated DKMS driver package because a two-year-old blog post looked confident. AMD’s current installation documentation says supported Ryzen APUs use the inbox driver supplied with Ubuntu 24.04.5. [rocm.docs.amd.com](https://rocm.docs.amd.com/en/latest/install/rocm.html?fam=ryzen\&gfx=gfx1151\&gpu=amd-ryzen-ai-max-pro-395\&i=pkgman\&os=ubuntu\&ubuntu-ver=26.04\&w=compute)
6. **Validate ROCm directly on the host.**
7. **Validate the same workload in a standalone container.**
8. **Join the Kubernetes cluster and add the device plugin.**
9. **Run the scheduled GPU-pod test.**

The initial host checks should include:

```bash
lspci -nnk | grep -A4 -E 'VGA|Display'
ls -l /dev/kfd
ls -l /dev/dri/renderD*
```

After installing ROCm:

```bash
rocminfo | grep -E 'Name:|Marketing Name:|gfx'
amd-smi static
```

The expected architecture is:

```text
gfx1151
```

The expected device name should identify the Ryzen AI Max+ 395 or Radeon 8060S. AMD’s installation documentation uses that exact processor as a recognised HSA device. [rocm.docs.amd.com](https://rocm.docs.amd.com/en/latest/install/rocm.html?fam=ryzen\&gfx=gfx1151\&gpu=amd-ryzen-ai-max-pro-395\&i=pkgman\&os=ubuntu\&ubuntu-ver=26.04\&w=compute)

Ubuntu 26.04.1 is also officially supported by current ROCm, but **24.04.5 remains the conservative selection** for this node: mature package availability, an established LTS base and no need to adopt the newest operating-system generation merely because version numbers have continued their relentless march. Ubuntu 24.04 receives standard security maintenance until May 2029. [rocm.docs.amd.com](https://rocm.docs.amd.com/en/docs-10.2.0/compatibility/compatibility-matrix.html)

So the settled baseline is:

> **GEEKOM A9 Mega 128 GB → Ubuntu Server 24.04.5 LTS → HWE kernel → inbox `amdgpu` → pinned ROCm user space → container validation → Kubernetes integration.**

That gives you a stable reference installation before introducing containers, Kubernetes and the other layers humans invented because one configuration file was apparently insufficient.

---

That's a nice list. From point 4 onwards, give me some more details. Include commands to run and expected output.

---

Below is the runbook I would use from point 4 onward.

It assumes:

- Ubuntu Server 24.04.5 LTS.
- The HWE kernel is installed and running.
- The machine will be named `a9-mega-gpu`.
- The existing cluster uses `kubeadm` and `containerd`.
- ROCm is pinned to **10.2.0**.
- The initial PyTorch baseline is **2.14.0**, partly because AMD’s current vLLM 0.32 pairing uses it. PyTorch 2.15 is also supported, but changing one layer at a time remains fashionable among people who enjoy knowing which layer broke. [ROCm Documentation](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html?rocm-ver=10.2.0\&utm_source=chatgpt.com)
- The standalone AMD device plugin is pinned to **1.31.0.12**, rather than pulling an unversioned image. [GitHub](https://github.com/ROCm/k8s-device-plugin/releases)

For k3s, RKE2 or MicroK8s, use sections 4–7 unchanged, replace the `kubeadm` join subsection with the distribution’s own node-join procedure, then continue with the device-plugin manifest and smoke pod.

# 4. Validate the hardware before installing ROCm

## 4.1 Confirm the kernel first

AMD requires at least Ubuntu’s HWE kernel `6.17.0-19.19~24.04.2` for Ryzen AI Max. A newer HWE kernel is acceptable. Do not proceed on Ubuntu’s original 6.8 kernel merely because it booted successfully and displayed a reassuring login prompt. [ROCm Documentation](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html)

```bash
uname -r

KERNEL_VERSION=$(uname -r | cut -d- -f1)

if dpkg --compare-versions "$KERNEL_VERSION" ge 6.17; then
    echo "PASS: kernel is new enough"
else
    echo "FAIL: HWE kernel 6.17 or later is required"
fi
```

Expected:

```text
6.17.0-...-generic
PASS: kernel is new enough
```

A newer version such as `7.x` is also acceptable. This is a failure:

```text
6.8.0-...-generic
FAIL: HWE kernel 6.17 or later is required
```

Verify that the HWE metapackage remains installed, so future kernel updates continue on the correct track:

```bash
apt-cache policy linux-generic-hwe-24.04
```

Expected:

```text
linux-generic-hwe-24.04:
  Installed: <version>
  Candidate: <same-or-newer-version>
```

## 4.2 Install diagnostic tools

```bash
sudo apt update

sudo apt install -y \
    pciutils \
    usbutils \
    lshw \
    nvme-cli \
    smartmontools \
    ethtool \
    iperf3 \
    lm-sensors \
    stress-ng \
    fio \
    jq \
    curl \
    wget \
    gpg
```

Create somewhere to retain results:

```bash
mkdir -p "$HOME/acceptance"/{hardware,rocm,container,kubernetes}
```

This distinction matters later. A machine passing a CPU stress test has not thereby passed ROCm, container, Kubernetes or model-serving acceptance. Computers enjoy collecting participation trophies too.

## 4.3 Check CPU, RAM and PCI devices

The A9 Mega should expose 16 physical CPU cores, 32 threads, approximately 125 GiB of usable memory when the BIOS graphics reservation is kept small, two 2.5GbE interfaces and the Radeon 8060S-class integrated GPU. [GEEKOM UK](https://www.geekom.co.uk/products/geekom-a9-mega-ai-mini-pc?utm_source=chatgpt.com)

Run:

```bash
{
    echo "=== OS ==="
    . /etc/os-release
    echo "$PRETTY_NAME"

    echo
    echo "=== Kernel ==="
    uname -a

    echo
    echo "=== CPU ==="
    lscpu | grep -E \
        'Model name|Socket|Core\(s\) per socket|Thread\(s\) per core|CPU\(s\):'

    echo
    echo "=== Memory ==="
    free -h

    echo
    echo "=== Block devices ==="
    lsblk -e7 -o NAME,MODEL,SIZE,FSTYPE,MOUNTPOINTS

    echo
    echo "=== Display devices ==="
    lspci -nnk | grep -A4 -Ei \
        'VGA compatible controller|Display controller'
} | tee "$HOME/acceptance/hardware/inventory.txt"
```

Representative CPU output:

```text
CPU(s):                                  32
Model name:                              AMD Ryzen AI Max+ 395 ...
Thread(s) per core:                      2
Core(s) per socket:                      16
Socket(s):                               1
```

Representative memory output:

```text
               total        used        free      shared  buff/cache   available
Mem:           125Gi       ...
```

Anything around 120–126 GiB is reasonable. Seeing only 32 or 64 GiB usually means an unnecessarily huge fixed graphics reservation has been configured in firmware.

The display-controller section should contain:

```text
Kernel driver in use: amdgpu
Kernel modules: amdgpu
```

The PCI description may say Radeon 8060S, Strix Halo or a device-family name. `rocminfo` will provide the useful compute identity later.

## 4.4 Confirm KFD and DRM device nodes

```bash
ls -l /dev/kfd
ls -l /dev/dri/renderD*
```

Expected shape:

```text
crw-rw---- 1 root render ... /dev/kfd
crw-rw---- 1 root render ... /dev/dri/renderD128
```

The render-node number might not be `128`, particularly if there are multiple graphics devices. The relevant facts are:

- `/dev/kfd` exists.
- At least one `/dev/dri/renderD*` node exists.
- They are owned by a suitable group, normally `render`.

If `/dev/kfd` is missing:

```bash
lsmod | grep amdgpu
sudo modprobe amdgpu

sudo journalctl -k -b |
    grep -Ei 'amdgpu|kfd|firmware|ring|timeout|failed' |
    tail -n 150
```

A healthy log should show `amdgpu` and KFD initialisation without firmware-load failures, queue-creation failures, ring timeouts or GPU resets.

Do not demand that the entire kernel log contain no warnings. Modern firmware emits warnings as a form of punctuation. Concentrate on errors involving `amdgpu`, `kfd`, firmware, NVMe, thermal shutdown or hardware faults.

## 4.5 Test both Ethernet interfaces

Before Kubernetes creates virtual interfaces and turns `ip link` into an archaeological site:

```bash
ip -br link
ip -br address
```

Then inspect the physical Ethernet devices:

```bash
for nic_path in /sys/class/net/en*; do
    [ -e "$nic_path" ] || continue
    nic=${nic_path##*/}

    echo "=== $nic ==="

    sudo ethtool "$nic" 2>/dev/null |
        grep -E 'Speed:|Duplex:|Link detected:'
done
```

With each port connected to a 2.5GbE-capable switch, expected output is:

```text
Speed: 2500Mb/s
Duplex: Full
Link detected: yes
```

If the switch is only gigabit, then `1000Mb/s` is expected and not a defect in the mini-PC.

For an actual throughput test, run this on another wired cluster node:

```bash
iperf3 -s
```

On the A9 Mega, identify the IP assigned to the first port:

```bash
ip -br address
```

Then test both transmit and receive directions:

```bash
iperf3 -c <SERVER_IP> -B <A9_LOCAL_IP> -P 4 -t 30
iperf3 -c <SERVER_IP> -B <A9_LOCAL_IP> -P 4 -t 30 -R
```

On a clean 2.5GbE path, a typical result is approximately:

```text
[SUM]   0.00-30.00 sec  8.x GBytes  2.2x Gbits/sec
```

Roughly 2.2–2.35 Gbit/s is healthy after protocol overhead. Repeat the test using the other physical interface and its local IP.

Investigate:

- Large or continuously increasing TCP retransmit counts.
- Throughput far below the negotiated link rate.
- Interface resets in `journalctl`.
- A port that disappears after a warm reboot.

Check the logs afterwards:

```bash
sudo journalctl -k -b |
    grep -Ei 'ethernet|r8169|r812|link.*down|reset|timeout'
```

A normal link-down event caused by unplugging a cable is not a hardware failure. Repeated resets while the cable remains connected are.

## 4.6 Check NVMe health

List controllers:

```bash
sudo nvme list
```

Typical shape:

```text
Node             Model                   Namespace  Usage
/dev/nvme0n1     <vendor and model>      1          ...
```

Read the health log:

```bash
sudo nvme smart-log /dev/nvme0 |
    tee "$HOME/acceptance/hardware/nvme-smart.txt"
```

Important healthy values:

```text
critical_warning                    : 0
media_errors                        : 0
num_err_log_entries                 : 0
```

A non-zero `num_err_log_entries` is not automatically fatal, but it deserves investigation, particularly if it rises during testing.

Run a non-destructive filesystem-level test. This writes only an 8 GiB disposable file under your home directory:

```bash
fio \
    --name=nvme-smoke \
    --filename="$HOME/.fio-smoke" \
    --size=8G \
    --rw=readwrite \
    --rwmixread=70 \
    --bs=1M \
    --iodepth=16 \
    --direct=1 \
    --runtime=60 \
    --time_based \
    --group_reporting |
    tee "$HOME/acceptance/hardware/fio.txt"

rm -f "$HOME/.fio-smoke"
```

The acceptance requirement is:

```text
err= 0
```

Do not make the throughput number a hard acceptance threshold. SSD model, encryption, filesystem and thermal state all affect it.

Check that the kernel did not record controller trouble:

```bash
sudo journalctl -k -b |
    grep -Ei 'nvme.*(error|timeout|reset|abort)'
```

Expected: no output.

## 4.7 CPU and cooling test

Open one SSH session and monitor sensors:

```bash
watch -n 2 sensors
```

In a second session:

```bash
stress-ng \
    --cpu 0 \
    --cpu-method matrixprod \
    --timeout 15m \
    --metrics-brief |
    tee "$HOME/acceptance/hardware/stress-ng.txt"
```

Expected ending:

```text
successful run completed
```

Afterwards:

```bash
sudo journalctl -k -b |
    grep -Ei 'thermal|thrott|overheat|mce|hardware error|watchdog'
```

Expected: no thermal shutdown, machine-check exception or hardware error.

High temperatures alone are not necessarily a failure in a compact 120 W system. The relevant failures are:

- Thermal shutdown.
- Persistent severe throttling.
- Fan stopping under load.
- Kernel hardware errors.
- Lockup or spontaneous reboot.

## 4.8 Reboot and unattended-start checks

Enable SSH before testing:

```bash
sudo systemctl enable --now ssh
systemctl is-enabled ssh
systemctl is-active ssh
```

Expected:

```text
enabled
active
```

Reboot:

```bash
sudo reboot
```

After reconnecting:

```bash
uptime
uname -r
ls -l /dev/kfd /dev/dri/renderD*
```

The machine should return without local intervention, retain the HWE kernel and recreate the GPU device nodes.

In firmware, enable the equivalent of:

```text
Restore after AC power loss: Power On
```

The exact wording varies. Test it manually:

1. Shut down cleanly.
2. Disconnect power after the machine is fully off.
3. Restore power.
4. Confirm that it boots and becomes reachable over SSH.

That test is not glamorous, but neither is travelling home because a brief power cut converted the GPU node into an expensive paperweight.

# 5. Install pinned ROCm user-space components

## 5.1 Keep the BIOS graphics reservation small

AMD describes this APU’s GPU memory as mapped system RAM, not a physically separate VRAM pool. AMD recommends keeping the fixed BIOS reservation small, around 0.5 GB, and increasing the dynamic TTM/GTT limit instead. [ROCm Documentation](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html)

Use:

```text
UMA frame buffer / dedicated VRAM: Auto or 512 MB
```

Do not permanently reserve 96 GB in firmware. That would leave Linux with roughly 32 GB merely so the same physical memory can wear a different label.

## 5.2 Add the ROCm 10.2 repository

Supported Ryzen APUs on Ubuntu 24.04.5 should use Ubuntu’s inbox `amdgpu` kernel driver. Do not install an unrelated `amdgpu-dkms` stack on top of it. [ROCm Documentation](https://rocm.docs.amd.com/en/docs-10.2.0/install/rocm.html)

Register AMD’s Ubuntu 24.04 repository:

```bash
sudo mkdir --parents --mode=0755 /etc/apt/keyrings

wget https://stable.repo.amd.com/rocm/gpg/packages.gpg -O - |
    gpg --dearmor |
    sudo tee /etc/apt/keyrings/amdrocm.gpg >/dev/null

sudo tee /etc/apt/sources.list.d/amdrocm-stable.sources >/dev/null <<'EOF'
X-Repo-Id: amdrocm-stable
Types: deb
URIs: https://stable.repo.amd.com/rocm/core/packages/ubuntu2404/
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/amdrocm.gpg
Enabled: yes
EOF

sudo apt update
```

Verify that the repository is visible:

```bash
apt-cache policy amdrocm10.2-gfx1151
```

Expected shape:

```text
amdrocm10.2-gfx1151:
  Installed: (none)
  Candidate: <version>
  Version table:
     <version> ... stable.repo.amd.com ...
```

AMD provides a `gfx1151`-specific ROCm base package for this GPU architecture. [ROCm Documentation](https://rocm.docs.amd.com/en/docs-10.2.0/install/rocm.html)

Install it:

```bash
sudo apt install -y amdrocm10.2-gfx1151
```

Confirm:

```bash
apt-cache policy amdrocm10.2-gfx1151
```

Expected:

```text
Installed: <version>
Candidate: <same-version>
```

Record the exact installed package set:

```bash
dpkg-query -W -f='${binary:Package}\t${Version}\n' 'amdrocm*' |
    sort |
    tee "$HOME/acceptance/rocm/packages.txt"
```

## 5.3 Grant your login account access

```bash
sudo usermod -a -G render,video "$LOGNAME"
```

AMD documents `render` and `video` as the normal GPU-access groups. [ROCm Documentation](https://rocm.docs.amd.com/en/docs-10.2.0/install/rocm.html)

Reboot or log out completely:

```bash
sudo reboot
```

After reconnecting:

```bash
id
```

Expected to include:

```text
groups=...,video,...,render,...
```

## 5.4 Raise the dynamic TTM limit

Install AMD’s helper:

```bash
sudo apt install -y pipx
pipx ensurepath

export PATH="$HOME/.local/bin:$PATH"

pipx install amd-debug-tools
```

Inspect the default:

```bash
amd-ttm
```

A 128 GB system may initially report something resembling:

```text
Current TTM pages limit: ... (62.82 GB)
Total system memory: 125.65 GB
```

Set a 100 GB upper limit:

```bash
amd-ttm --set 100
```

Expected:

```text
Successfully set TTM pages limit to ... (100.00 GB)
Configuration written to /etc/modprobe.d/ttm.conf
NOTE: You need to reboot for changes to take effect.
```

AMD uses 100 GB as its own example for a nominal 128 GB system. This is a mapping limit, not a permanent 100 GB reservation. The CPU and GPU still compete for the same physical RAM. [ROCm Documentation](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html)

Reboot:

```bash
sudo reboot
```

Verify:

```bash
amd-ttm
cat /etc/modprobe.d/ttm.conf
```

Expected:

```text
Current TTM pages limit: ... (100.00 GB)
Total system memory: approximately 125 GB
```

# 6. Validate ROCm directly on the host

## 6.1 Confirm that ROCm identifies the correct architecture

AMD’s own installation check uses `rocminfo`. [ROCm Documentation](https://rocm.docs.amd.com/en/docs-10.2.0/install/rocm.html)

Run:

```bash
rocminfo |
    grep -E '^[[:space:]]*(Name:|Marketing Name:)' |
    tee "$HOME/acceptance/rocm/rocminfo-summary.txt"
```

There will also be CPU agents. The important GPU lines are:

```text
Name:                    gfx1151
Marketing Name:          AMD Radeon(TM) 8060S Graphics
```

If `gfx1151` is absent, stop. Do not attempt to repair that with environment variables such as `HSA_OVERRIDE_GFX_VERSION`. That merely gives the software a forged identity card.

Check AMD SMI:

```bash
amd-smi version |
    tee "$HOME/acceptance/rocm/amd-smi-version.txt"
```

Expected output should identify the AMD SMI tool/library and the installed ROCm generation. Exact build strings vary.

Also try:

```bash
amd-smi list
```

Expected shape:

```text
GPU: 0
```

Some optional telemetry fields can be limited on APUs. Failure to show every discrete-GPU sensor is less important than `rocminfo`, successful compute and clean kernel logs.

## 6.2 Install a pinned PyTorch environment

Create an isolated environment rather than depositing experimental Python packages directly into the operating system’s bloodstream:

```bash
sudo apt install -y python3.12-venv

python3.12 -m venv "$HOME/venvs/rocm102-pytorch214"

source "$HOME/venvs/rocm102-pytorch214/bin/activate"

python -m pip install --upgrade pip
```

Install AMD’s `gfx1151` wheels:

```bash
python -m pip install \
    --index-url https://stable.repo.amd.com/rocm/whl-next/ \
    "torch[device-gfx1151]==2.14.0+rocm10.2.0" \
    "torchvision[device-gfx1151]==0.29.0+rocm10.2.0" \
    "torchaudio==2.11.0.3+rocm10.2.0"
```

AMD’s current ROCm 10.2 documentation supports PyTorch 2.14 on `gfx1151`; it is also the current pairing documented for vLLM 0.32. [ROCm Documentation](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html?rocm-ver=10.2.0\&utm_source=chatgpt.com)

Check dependency consistency:

```bash
python -m pip check
```

Expected:

```text
No broken requirements found.
```

## 6.3 Run a matrix-compute smoke test

Create the test:

```bash
cat > "$HOME/acceptance/rocm/matmul-smoke.py" <<'PY'
import time
import torch

print("torch:", torch.__version__)
print("HIP:", torch.version.hip)
print("available:", torch.cuda.is_available())

assert torch.cuda.is_available(), "ROCm device is not available to PyTorch"

print("device:", torch.cuda.get_device_name(0))
print("architectures:", torch.cuda.get_arch_list())

n = 8192

a = torch.randn((n, n), device="cuda", dtype=torch.float16)
b = torch.randn((n, n), device="cuda", dtype=torch.float16)

torch.cuda.synchronize()
start = time.perf_counter()

c = a @ b

torch.cuda.synchronize()
elapsed = time.perf_counter() - start

finite = bool(torch.isfinite(c).all().item())
tflops = (2 * n**3 / elapsed) / 1e12

print("shape:", tuple(c.shape))
print("finite:", finite)
print("elapsed_seconds:", round(elapsed, 3))
print("estimated_TFLOP_per_s:", round(tflops, 2))

assert tuple(c.shape) == (n, n)
assert finite

print("PASS: ROCm matrix multiplication")
PY
```

Run it:

```bash
python "$HOME/acceptance/rocm/matmul-smoke.py" |
    tee "$HOME/acceptance/rocm/matmul-smoke.txt"
```

Expected shape:

```text
torch: 2.14.0+rocm10.2.0
HIP: <non-empty version>
available: True
device: AMD Radeon(TM) 8060S Graphics
architectures: [... 'gfx1151' ...]
shape: (8192, 8192)
finite: True
elapsed_seconds: <value>
estimated_TFLOP_per_s: <value>
PASS: ROCm matrix multiplication
```

Do not use the displayed TFLOP/s result as a purchasing benchmark. This is a startup and correctness test, not a carefully warmed, repeated and statistically analysed benchmark.

Check the kernel afterwards:

```bash
sudo journalctl -k --since '-10 minutes' |
    grep -Ei 'amdgpu|kfd|gpu fault|page fault|ring|timeout|reset|failed'
```

Some normal startup lines can appear. Fail the test if you see:

- GPU reset.
- Ring timeout.
- KFD queue failure.
- Repeated GPU page faults.
- Firmware failure.
- Machine lockup.

## 6.4 Test a large shared-memory allocation

This test deliberately places pressure on shared RAM. Run it through SSH while the machine is otherwise idle. Keep another shell open with:

```bash
watch -n 1 free -h
```

Create the allocation test:

```bash
cat > "$HOME/acceptance/rocm/memory-boundary.py" <<'PY'
import gc
import sys
import torch

assert torch.cuda.is_available(), "ROCm device is unavailable"

DTYPE = torch.float16
BLOCK_GIB = 2
TARGETS_GIB = (16, 32, 64, 80)

bytes_per_element = torch.empty((), dtype=DTYPE).element_size()
elements_per_block = BLOCK_GIB * 1024**3 // bytes_per_element

print("device:", torch.cuda.get_device_name(0))
print("block_size_GiB:", BLOCK_GIB)

for target_gib in TARGETS_GIB:
    blocks = []

    try:
        for _ in range(target_gib // BLOCK_GIB):
            block = torch.empty(
                elements_per_block,
                dtype=DTYPE,
                device="cuda",
            )

            # Touch every page, rather than merely reserving address space.
            block.fill_(1)
            blocks.append(block)

        torch.cuda.synchronize()

        print(f"PASS: allocated and touched {target_gib} GiB")

    except RuntimeError as exc:
        print(f"FAIL: {target_gib} GiB")
        print(exc)
        sys.exit(1)

    finally:
        del blocks
        gc.collect()
        torch.cuda.empty_cache()

print("PASS: memory boundary test")
PY
```

Run:

```bash
python "$HOME/acceptance/rocm/memory-boundary.py" |
    tee "$HOME/acceptance/rocm/memory-boundary.txt"
```

Expected:

```text
device: AMD Radeon(TM) 8060S Graphics
block_size_GiB: 2
PASS: allocated and touched 16 GiB
PASS: allocated and touched 32 GiB
PASS: allocated and touched 64 GiB
PASS: allocated and touched 80 GiB
PASS: memory boundary test
```

An 80 GiB pass is a reasonable initial acceptance boundary. Do not immediately push to 100 GiB. The OS, SSH, ROCm, container runtime, kubelet, CNI and model server still need memory, in a rare outbreak of software having physical consequences.

If it fails:

```bash
amd-ttm
uname -r
free -h

sudo journalctl -k --since '-15 minutes' |
    grep -Ei 'amdgpu|kfd|oom|out of memory|gpu fault|page fault|reset|timeout'
```

Treat a failure at 64 or 80 GiB as unresolved until you identify whether it came from:

- The old TTM limit still being active.
- Failure to reboot after changing TTM.
- An unsupported kernel.
- Other resident workloads.
- A GPU fault.
- Ordinary system-memory exhaustion.

# 7. Validate the same workload in a container

Since this will become a Kubernetes node, use `containerd` now rather than installing Docker solely to uninstall or ignore it later.

## 7.1 Install and configure containerd

```bash
sudo apt install -y containerd

sudo mkdir -p /etc/containerd

containerd config default |
    sudo tee /etc/containerd/config.toml >/dev/null
```

Set the `systemd` cgroup driver:

```bash
sudo sed -ri \
    's/(SystemdCgroup = )false/\1true/' \
    /etc/containerd/config.toml

grep -n 'SystemdCgroup' /etc/containerd/config.toml
```

Expected:

```text
SystemdCgroup = true
```

Check that CRI has not been disabled:

```bash
if grep -Eq 'disabled_plugins.*"cri"' /etc/containerd/config.toml; then
    echo "FAIL: containerd CRI plugin is disabled"
else
    echo "PASS: CRI is not disabled"
fi
```

Restart:

```bash
sudo systemctl enable --now containerd
sudo systemctl restart containerd

systemctl is-active containerd
```

Expected:

```text
active
```

Verify the runtime plugin:

```bash
sudo ctr plugins ls |
    grep -E 'io.containerd.(grpc.v1.cri|cri.v1.runtime)'
```

Expected to end with:

```text
ok
```

Kubernetes recommends the `systemd` cgroup driver for both kubelet and container runtime, and requires containerd’s CRI integration to remain enabled. [Kubernetes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)

## 7.2 Pull the pinned ROCm container

Use the `k8s.io` containerd namespace, which is also used by the Kubernetes CRI:

```bash
IMAGE='docker.io/rocm/pytorch:rocm10.2.0_ubuntu24.04_py3.12_pytorch_release_2.14.0'

sudo ctr -n k8s.io images pull "$IMAGE"
```

Expected ending:

```text
unpacking linux/amd64 ... done
```

Confirm:

```bash
sudo ctr -n k8s.io images ls | grep 'rocm/pytorch'
```

## 7.3 Run the container smoke test

Create a smaller test script:

```bash
cat > /tmp/rocm-container-smoke.py <<'PY'
import time
import torch

print("torch:", torch.__version__)
print("HIP:", torch.version.hip)
print("available:", torch.cuda.is_available())

assert torch.cuda.is_available()

print("device:", torch.cuda.get_device_name(0))
print("architectures:", torch.cuda.get_arch_list())

n = 8192
a = torch.randn((n, n), device="cuda", dtype=torch.float16)
b = torch.randn((n, n), device="cuda", dtype=torch.float16)

torch.cuda.synchronize()
start = time.perf_counter()
c = a @ b
torch.cuda.synchronize()

print("shape:", tuple(c.shape))
print("finite:", bool(torch.isfinite(c).all().item()))
print("elapsed_seconds:", round(time.perf_counter() - start, 3))
print("PASS: container ROCm test")
PY
```

Run it:

```bash
sudo ctr -n k8s.io run \
    --rm \
    --privileged \
    --mount \
type=bind,src=/tmp/rocm-container-smoke.py,dst=/tmp/rocm-container-smoke.py,options=rbind:ro \
    "$IMAGE" \
    rocm-standalone-smoke \
    python3 /tmp/rocm-container-smoke.py |
    tee "$HOME/acceptance/container/rocm-smoke.txt"
```

For this one diagnostic, `--privileged` gives the container access to host devices, including `/dev/kfd` and `/dev/dri`. It is not the production workload security model. The Kubernetes device plugin will later provide only the selected GPU resources. [GitHub](https://github.com/containerd/containerd/blob/main/cmd/ctr/commands/run/run_unix.go?utm_source=chatgpt.com)

Expected:

```text
torch: 2.14.0+rocm10.2.0
HIP: <non-empty version>
available: True
device: AMD Radeon(TM) 8060S Graphics
architectures: [... 'gfx1151' ...]
shape: (8192, 8192)
finite: True
elapsed_seconds: <value>
PASS: container ROCm test
```

At this stage you have established:

- The host kernel works.
- ROCm user space works.
- PyTorch works.
- Large shared allocations work.
- A container can use the host’s KFD/DRM interfaces.

You have not yet established that Kubernetes advertises or schedules the GPU.

# 8. Join the Kubernetes cluster and install the device plugin

## 8.1 Prepare the worker

Set the hostname before joining:

```bash
sudo hostnamectl set-hostname a9-mega-gpu
hostnamectl
```

Expected:

```text
Static hostname: a9-mega-gpu
```

Disable swap:

```bash
sudo swapoff -a
sudo cp /etc/fstab /etc/fstab.pre-kubernetes

sudo sed -ri \
    '/[[:space:]]+swap[[:space:]]+/s/^/#/' \
    /etc/fstab

swapon --show
```

Expected: no output from `swapon --show`.

Load Kubernetes networking modules:

```bash
sudo tee /etc/modules-load.d/kubernetes.conf >/dev/null <<'EOF'
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

Apply the networking sysctls:

```bash
sudo tee /etc/sysctl.d/99-kubernetes-cri.conf >/dev/null <<'EOF'
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

Verify:

```bash
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward
```

Expected:

```text
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
```

## 8.2 Match the cluster’s Kubernetes minor version

On a machine with working `kubectl` access:

```bash
kubectl version -o json |
    jq -r '.serverVersion.gitVersion'
```

Example:

```text
v1.37.2
```

Extract the minor:

```bash
kubectl version -o json |
    jq -r '.serverVersion.gitVersion' |
    sed -E 's/^(v[0-9]+\.[0-9]+).*/\1/'
```

Example:

```text
v1.37
```

On the A9 Mega, set the value to whatever your cluster actually uses:

```bash
K8S_MINOR='v1.37'
```

Do not blindly use `v1.37` merely because it appears in this example. Match your control plane.

Install the repository key and package source:

```bash
sudo apt install -y ca-certificates curl gpg

sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL \
    "https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key" |
    sudo gpg --dearmor \
        -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo \
"deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" |
    sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Install:

```bash
sudo apt update

sudo apt install -y \
    kubelet \
    kubeadm \
    kubectl

sudo apt-mark hold \
    kubelet \
    kubeadm \
    kubectl
```

Verify:

```bash
kubeadm version -o short
kubelet --version
kubectl version --client
```

All three should report the intended Kubernetes minor version. Kubernetes maintains a separate package repository for each minor release, hence the explicit versioned URL. [Kubernetes](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

## 8.3 Join the node

On a control-plane node:

```bash
sudo kubeadm token create --print-join-command
```

That produces something resembling:

```bash
kubeadm join <CONTROL_PLANE_IP>:6443 \
    --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH>
```

Kubeadm join tokens normally expire, and the documented command creates a fresh command containing the required discovery hash. [Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/adding-linux-nodes/)

Run the resulting command on the A9 Mega, adding the containerd socket explicitly:

```bash
sudo kubeadm join <CONTROL_PLANE_IP>:6443 \
    --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH> \
    --cri-socket unix:///run/containerd/containerd.sock
```

Expected ending:

```text
This node has joined the cluster
```

From your management machine:

```bash
kubectl get nodes -o wide
```

Expected, after the existing CNI initialises the worker:

```text
NAME           STATUS   ROLES    AGE   VERSION   INTERNAL-IP
a9-mega-gpu    Ready    <none>   ...   ...       ...
```

If it remains `NotReady`:

```bash
kubectl describe node a9-mega-gpu
kubectl get pods -A -o wide --field-selector spec.nodeName=a9-mega-gpu

sudo journalctl -u kubelet -b --no-pager |
    tail -n 200
```

Resolve node/CNI readiness before introducing the GPU device plugin. Layering failures on top of failures is how infrastructure acquires folklore.

## 8.4 Label and taint the worker manually

On your management machine:

```bash
NODE='a9-mega-gpu'

kubectl label node "$NODE" \
    accelerator=amd-gfx1151 \
    --overwrite

kubectl taint node "$NODE" \
    dedicated=llm-gpu:NoSchedule \
    --overwrite
```

Expected:

```text
node/a9-mega-gpu labeled
node/a9-mega-gpu tainted
```

Verify:

```bash
kubectl get node "$NODE" --show-labels

kubectl describe node "$NODE" |
    grep -A3 '^Taints:'
```

This avoids NFD and the AMD labeller. There is one known GPU node. Manually identifying it is not a governance crisis.

## 8.5 Deploy only the standalone AMD device plugin

AMD describes the standard device plugin as the option for basic GPU allocation without the health-monitoring and fleet-management machinery. [instinct.docs.amd.com](https://instinct.docs.amd.com/projects/k8s-device-plugin/en/latest/user-guide/installation.html)

The official manifest uses a privileged container with `/sys` and the kubelet device-plugin directory mounted. The manifest below retains that layout, restricts it to your labelled worker, adds the taint toleration and pins the current image tag. [GitHub](https://raw.githubusercontent.com/ROCm/k8s-device-plugin/v1.31.0.12/k8s-ds-amdgpu-dp.yaml)

Create `amd-device-plugin.yaml`:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: amdgpu-device-plugin-daemonset
  namespace: kube-system

spec:
  selector:
    matchLabels:
      name: amdgpu-dp-ds

  template:
    metadata:
      labels:
        name: amdgpu-dp-ds

    spec:
      priorityClassName: system-node-critical
      restartPolicy: Always

      nodeSelector:
        kubernetes.io/arch: amd64
        accelerator: amd-gfx1151

      tolerations:
        - key: dedicated
          operator: Equal
          value: llm-gpu
          effect: NoSchedule

      containers:
        - name: amdgpu-dp-cntr
          image: docker.io/rocm/k8s-device-plugin:1.31.0.12
          imagePullPolicy: IfNotPresent

          securityContext:
            privileged: true
            capabilities:
              drop:
                - ALL

          volumeMounts:
            - name: device-plugins
              mountPath: /var/lib/kubelet/device-plugins

            - name: sys
              mountPath: /sys

      volumes:
        - name: device-plugins
          hostPath:
            path: /var/lib/kubelet/device-plugins

        - name: sys
          hostPath:
            path: /sys
```

Apply:

```bash
kubectl apply -f amd-device-plugin.yaml
```

Expected:

```text
daemonset.apps/amdgpu-device-plugin-daemonset created
```

Wait for it:

```bash
kubectl -n kube-system rollout status \
    daemonset/amdgpu-device-plugin-daemonset \
    --timeout=120s
```

Expected:

```text
daemon set "amdgpu-device-plugin-daemonset" successfully rolled out
```

Inspect placement:

```bash
kubectl -n kube-system get pods \
    -l name=amdgpu-dp-ds \
    -o wide
```

Expected:

```text
NAME                                  READY   STATUS    NODE
amdgpu-device-plugin-daemonset-...    1/1     Running   a9-mega-gpu
```

Inspect the logs:

```bash
PLUGIN_POD=$(
    kubectl -n kube-system get pods \
        -l name=amdgpu-dp-ds \
        -o jsonpath='{.items[0].metadata.name}'
)

kubectl -n kube-system logs "$PLUGIN_POD" --tail=100
```

There should be no fatal errors involving:

- Missing `amdgpu`.
- Missing KFD topology.
- Inaccessible `/sys`.
- Failure to connect to the kubelet device-plugin socket.
- Zero detected GPUs.

AMD documents the capacity check as the final device-plugin verification. [instinct.docs.amd.com](https://instinct.docs.amd.com/projects/k8s-device-plugin/en/latest/user-guide/installation.html)

Run:

```bash
kubectl get node "$NODE" -o json |
    jq -r '
        [
          .metadata.name,
          .status.capacity["amd.com/gpu"],
          .status.allocatable["amd.com/gpu"]
        ] | @tsv
    '
```

Expected:

```text
a9-mega-gpu    1    1
```

A result containing `null` means the plugin has not registered the GPU successfully.

Kubernetes exposes AMD GPUs through the vendor device plugin as the extended resource `amd.com/gpu`. [Kubernetes](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)

# 9. Run a scheduled Kubernetes GPU test

This is the first test that proves all of these together:

- Scheduler selection.
- Taint tolerance.
- Device-plugin allocation.
- KFD and DRM injection.
- ROCm container runtime.
- PyTorch compute.

## 9.1 Create the smoke pod

Save as `rocm-smoke.yaml`:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: rocm-smoke

spec:
  restartPolicy: Never

  nodeSelector:
    accelerator: amd-gfx1151

  tolerations:
    - key: dedicated
      operator: Equal
      value: llm-gpu
      effect: NoSchedule

  containers:
    - name: pytorch
      image: docker.io/rocm/pytorch:rocm10.2.0_ubuntu24.04_py3.12_pytorch_release_2.14.0
      imagePullPolicy: IfNotPresent

      command:
        - /bin/bash
        - -lc

      args:
        - |
          set -euo pipefail

          echo "=== GPU device nodes ==="
          ls -l /dev/kfd
          ls -l /dev/dri/renderD*

          echo
          echo "=== PyTorch ROCm test ==="

          python3 - <<'PY'
          import time
          import torch

          print("torch:", torch.__version__)
          print("HIP:", torch.version.hip)
          print("available:", torch.cuda.is_available())

          assert torch.cuda.is_available(), "GPU unavailable"

          print("device:", torch.cuda.get_device_name(0))
          print("architectures:", torch.cuda.get_arch_list())

          n = 8192

          a = torch.randn(
              (n, n),
              device="cuda",
              dtype=torch.float16,
          )

          b = torch.randn(
              (n, n),
              device="cuda",
              dtype=torch.float16,
          )

          torch.cuda.synchronize()
          start = time.perf_counter()

          c = a @ b

          torch.cuda.synchronize()
          elapsed = time.perf_counter() - start

          finite = bool(torch.isfinite(c).all().item())

          print("shape:", tuple(c.shape))
          print("finite:", finite)
          print("elapsed_seconds:", round(elapsed, 3))

          assert tuple(c.shape) == (n, n)
          assert finite

          print("PASS: scheduled Kubernetes ROCm workload")
          PY

      resources:
        requests:
          cpu: "2"
          memory: "4Gi"

        limits:
          cpu: "8"
          memory: "16Gi"
          amd.com/gpu: 1
```

Kubernetes permits the GPU resource to appear only in `limits`; the scheduler automatically treats that value as the corresponding request. [Kubernetes](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)

Apply:

```bash
kubectl delete pod rocm-smoke --ignore-not-found

kubectl apply -f rocm-smoke.yaml
```

Expected:

```text
pod/rocm-smoke created
```

Check placement:

```bash
kubectl get pod rocm-smoke -o wide
```

The `NODE` column must be:

```text
a9-mega-gpu
```

Follow startup and output:

```bash
kubectl get pod rocm-smoke -w
```

In a second terminal:

```bash
kubectl logs -f rocm-smoke
```

Expected log shape:

```text
=== GPU device nodes ===
crw-rw---- ... /dev/kfd
crw-rw---- ... /dev/dri/renderD128

=== PyTorch ROCm test ===
torch: 2.14.0+rocm10.2.0
HIP: <non-empty version>
available: True
device: AMD Radeon(TM) 8060S Graphics
architectures: [... 'gfx1151' ...]
shape: (8192, 8192)
finite: True
elapsed_seconds: <value>
PASS: scheduled Kubernetes ROCm workload
```

Check the final phase:

```bash
kubectl get pod rocm-smoke \
    -o jsonpath='{.status.phase}{"\n"}'
```

Expected:

```text
Succeeded
```

Confirm that the pod actually requested the GPU:

```bash
kubectl get pod rocm-smoke -o json |
    jq '.spec.containers[0].resources'
```

Expected:

```json
{
  "limits": {
    "amd.com/gpu": "1",
    "cpu": "8",
    "memory": "16Gi"
  },
  "requests": {
    "cpu": "2",
    "memory": "4Gi"
  }
}
```

No manual `/dev/kfd` mount and no privileged workload container should be required. The device plugin is responsible for allocating the device.

# Memory scheduling for real model pods

The smoke pod’s `16Gi` limit is appropriate only because its matrices are small. It is not a template for a 70B model server.

The CPU and GPU share the same physical LPDDR5X memory. Operationally, treat GPU model allocations as pressure on node RAM regardless of whether a particular monitoring tool reports them under “VRAM”, GTT, process RSS or something similarly eager to obscure the physical situation. [ROCm Documentation](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html)

For an initial large-model deployment, a starting point might be:

```yaml
resources:
  requests:
    cpu: "8"
    memory: "96Gi"

  limits:
    cpu: "24"
    memory: "108Gi"
    amd.com/gpu: 1
```

Those are starting values, not universal truths. Adjust them from measured model-weight, KV-cache, runtime and CPU-memory consumption.

The intent is to leave roughly 15–20 GiB for:

- Ubuntu.
- Page tables.
- Kubelet.
- Containerd.
- CNI.
- SSH and monitoring.
- Filesystem cache.
- Humanity’s inevitable sidecar container.

Keep the `dedicated=llm-gpu:NoSchedule` taint and avoid general-purpose workloads on this node.

# Final reboot and recovery acceptance

Once the Kubernetes smoke pod passes, test the lifecycle rather than declaring success while everything is warm and conveniently cached.

From the management machine:

```bash
NODE='a9-mega-gpu'

kubectl cordon "$NODE"

kubectl drain "$NODE" \
    --ignore-daemonsets \
    --delete-emptydir-data
```

Expected:

```text
node/a9-mega-gpu cordoned
node/a9-mega-gpu drained
```

Reboot the node:

```bash
ssh a9-mega-gpu sudo reboot
```

Watch it return:

```bash
kubectl get nodes -w
```

Then:

```bash
kubectl wait \
    --for=condition=Ready \
    "node/$NODE" \
    --timeout=10m
```

Expected:

```text
node/a9-mega-gpu condition met
```

Recheck GPU registration:

```bash
kubectl get node "$NODE" -o json |
    jq -r '
        [
          .status.capacity["amd.com/gpu"],
          .status.allocatable["amd.com/gpu"]
        ] | @tsv
    '
```

Expected:

```text
1    1
```

Make the node schedulable again:

```bash
kubectl uncordon "$NODE"
```

Expected:

```text
node/a9-mega-gpu uncordoned
```

Repeat the scheduled test:

```bash
kubectl delete pod rocm-smoke --ignore-not-found
kubectl apply -f rocm-smoke.yaml
kubectl logs -f rocm-smoke
```

It must reach the same `PASS` result after a cold software state.

# Acceptance status definitions

Use these as separate gates:

1. **Static hardware pass:** CPU, RAM, both Ethernet ports, NVMe, kernel, `amdgpu`, `/dev/kfd` and render node all verified.
2. **Host ROCm pass:** `rocminfo` reports `gfx1151`, and host PyTorch completes a correct matrix operation.
3. **Memory-boundary pass:** the 80 GiB touched-allocation test completes without GPU faults, OOM or reset.
4. **Container pass:** the pinned ROCm image completes the same matrix test under containerd.
5. **Kubernetes integration pass:** the device plugin reports capacity and allocatable `amd.com/gpu: 1`.
6. **Scheduled-workload pass:** an unprivileged Kubernetes pod receives the GPU and completes the matrix test.
7. **Recovery pass:** reboot, kubelet restart and device-plugin re-registration all succeed without manual repair.
8. **Full-track acceptance:** your actual model server, chosen model, quantisation and intended context length load successfully and survive sustained requests.

Passing step 6 does not confirm step 8. It confirms that the plumbing works. The actual LLM workload remains the final judge, as usual, because static configuration has never missed an opportunity to appear healthier than reality.
# Terraform VM Deployment

This folder contains Terraform configuration to create a single Ubuntu VM using libvirt. This VM can be used to test other parts of the repository, such as Ansible hardening.

## Prerequisites
- Install [Terraform](https://www.terraform.io/)
- Install the libvirt Terraform provider (version 0.8.3 is pinned)
- Install `genisoimage` (required for CloudInit ISO creation)
- Ensure you have QEMU/KVM and libvirt set up on your host

## Usage

1. **Initialize Terraform:**
   ```sh
   terraform init
   ```
   This will download the required provider and set up the working directory.

2. **Review and Edit Variables:**
   - Edit `main.tf` or variable files if you want to customize VM settings (memory, vCPU, image, etc).
   - By default, the VM uses the latest Ubuntu cloud image and the default libvirt network.

3. **Apply the Configuration:**
   ```sh
   terraform apply
   ```
   - Review the plan and confirm to create the VM.
   - The VM will be provisioned and started.

4. **Get the VM IP Address:**
   - After creation, Terraform will output the VM's IP address.
   - You can also run:
     ```sh
     terraform output vm_ip
     ```

5. **Access the VM:**
   - Use SSH with the key configured in your cloud-init file.
   - Example:
     ```sh
     ssh ubuntu@<VM_IP>
     ```

## Notes
- The VM is intended for testing and integration with other tools in this repository (e.g., Ansible hardening).
- You can destroy the VM when finished:
  ```sh
  terraform destroy
  ```
- For troubleshooting, check the libvirt logs and Terraform output.

## Version Info
- Libvirt provider version: 0.8.3
- Make sure `genisoimage` is installed for CloudInit support.
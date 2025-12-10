# 🔗 Terraform Resource Dependencies Lab

In this lab, I learned how to **identify and use implicit and explicit dependencies in Terraform**, create resources that depend on each other, and apply/destroy configurations cleanly using `terraform plan`, `apply`, and `destroy`.

---

## 📋 Lab Overview

**Goal:**

* Understand implicit vs explicit dependencies
* Create resources that depend on other resources
* Use `depends_on` to enforce resource ordering
* Use reference expressions to create implicit dependencies
* Generate and use a TLS private key inside another resource

**Learning Outcomes:**

* Identify when Terraform automatically infers dependencies
* Use `depends_on` to explicitly define dependencies
* Create `tls_private_key` and read exported attributes
* Use reference expressions to link resources
* Safely apply and destroy dependent resources

---

## 🛠 Step-by-Step Journey

### Step 1: Identify Dependency Types

**Questions Reviewed:**

| Question                                                                       | Answer                | Notes                                       |
| ------------------------------------------------------------------------------ | --------------------- | ------------------------------------------- |
| Which argument is used to explicitly set dependencies?                         | `depends_on`          | Enforces resource ordering manually         |
| Resource A relies on Resource B but doesn’t use its attributes — what is this? | Explicit dependency   | Because we manually declare it              |
| How do we make use of implicit dependency?                                     | Reference expressions | Terraform infers dependencies automatically |

---

### Step 2: Create the TLS Private Key Resource

**Location:**

```
/root/terraform-projects/key-generator
```

**Created file:** `key.tf`

**Resource Block:**

```hcl
resource "tls_private_key" "pvt_key" {
  algorithm   = "RSA"
  rsa_bits    = 4096
}
```

**Execution Commands:**

```bash
cd /root/terraform-projects/key-generator
terraform init
terraform plan
terraform apply
```

* Generated a secure RSA private key
* Resource exists only in Terraform state
* Verified using:

```bash
terraform show
```

---

### Step 3: Use the Private Key in a `local_file` Resource

**Added to `key.tf`:**

```hcl
resource "local_file" "key_details" {
  filename = "/root/key.txt"
  content  = tls_private_key.pvt_key.private_key_pem
}
```

**Commands:**

```bash
terraform init         # resolved dependency lock issue
terraform plan
terraform apply
```

* Implicit dependency: `local_file` depends on `tls_private_key` automatically because we referenced its attribute.

---

### Step 4: Destroy Both Resources

```bash
terraform destroy
# typed "yes"
```

* Cleanly removed both the private key and the generated file.

---

### Step 5: Create Explicit Dependencies (No Reference Expressions)

**Path:**

```
/root/terraform-projects/explicit-dependency
```

**Created:** `main.tf`

**Resources:**

```hcl
resource "local_file" "whale" {
  filename   = "/root/whale"
  content    = "whale"

  depends_on = [
    local_file.krill
  ]
}

resource "local_file" "krill" {
  filename = "/root/krill"
  content  = "krill"
}
```

**Commands:**

```bash
cd /root/terraform-projects/explicit-dependency
terraform init
terraform plan
terraform apply
```

* `whale` explicitly depends on `krill`
* Even with **no references**, Terraform ensures `krill` is created first.

---

## ✅ Key Commands Summary

| Task                           | Command                             |
| ------------------------------ | ----------------------------------- |
| Initialise Terraform directory | `terraform init`                    |
| Preview resource actions       | `terraform plan`                    |
| Apply configuration            | `terraform apply`                   |
| Destroy resources              | `terraform destroy`                 |
| Inspect resource details       | `terraform show`                    |
| Create private key             | `resource "tls_private_key" …`      |
| Create local file              | `resource "local_file" …`           |
| Define explicit dependency     | `depends_on = [resource.type.name]` |
| Create implicit dependency     | Use a reference expression          |

---

## 💡 Notes / Tips

* **Implicit dependencies** are created when one resource references an attribute of another.
* **Explicit dependencies** are required when resources must be ordered but do not interact directly.
* The `tls_private_key` resource never writes a file by itself — its output lives only in state.
* Always run `terraform init` when creating new directories or when dependency lock files change.
* `depends_on` is powerful — but only use it when Terraform can't infer relationships automatically.

---

## 📌 Lab Summary

| Step                                 | Status | Key Takeaways                  |
| ------------------------------------ | ------ | ------------------------------ |
| Identify dependency types            | ✅      | Implicit vs explicit now clear |
| Create private key with TLS provider | ✅      | RSA 4096 key created           |
| Use private key in a `local_file`    | ✅      | Implicit dependency created    |
| Destroy resources                    | ✅      | Clean teardown                 |
| Build explicit dependency example    | ✅      | `depends_on` enforces ordering |

---

## ✅ References

* [Terraform `depends_on` Meta-Argument](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)
* [`tls_private_key` Resource Documentation](https://registry.terraform.io/providers/hashicorp/tls/latest/docs/resources/private_key)
* [`local_file` Resource Documentation](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file)
* [Terraform State & Show](https://developer.hashicorp.com/terraform/cli/state/show)

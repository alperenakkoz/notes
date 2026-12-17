# Amazon S3 Storage Classes

Amazon S3 provides storage classes spanning ultra-low-latency active workloads to long-term cold archival. The table below is ordered from **hottest (lowest latency / most frequent access)** to **coldest (lowest storage cost / archive)**.

## Storage Classes Comparison (Hot → Cold)

| Storage Class | Designed For | Retrieval Time | Durability | Availability | AZs | Min Storage Duration | Min Billable Object Size | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **S3 Express One Zone** (`EXPRESS_ONEZONE`) | Ultra-fast, compute-adjacent data (Directory Buckets) | **Single-digit ms** | 99.999999999% | 99.99% | **1** | 1 hour | None | Stored in a single chosen Availability Zone |
| **S3 Standard** (`STANDARD`) | Frequently accessed general-purpose data | Milliseconds | 99.999999999% | 99.99% | >= 3 | None | None | Default general-purpose class |
| **S3 Intelligent-Tiering** (`INTELLIGENT_TIERING`) | Unknown or changing access patterns | Milliseconds *(or async opt-in)* | 99.999999999% | 99.9% | >= 3 | None | None | Per-object monitoring/automation fee; **no retrieval fees**; objects < 128 KB stay in Frequent Access ([Details](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html)) |
| **S3 Standard-IA** (`STANDARD_IA`) | Long-lived, infrequent access (~once/month) | Milliseconds | 99.999999999% | 99.9% | >= 3 | **30 days** | **128 KB** | Per-GB retrieval fees apply |
| **S3 One Zone-IA** (`ONEZONE_IA`) | Recreatable, infrequently accessed data | Milliseconds | 99.999999999% | 99.5% | **1** | **30 days** | **128 KB** | Per-GB retrieval fees; **not resilient to AZ loss** |
| **S3 Glacier Instant Retrieval** (`GLACIER_IR`) | Long-lived archive accessed ~once/quarter | Milliseconds | 99.999999999% | 99.9% | >= 3 | **90 days** | **128 KB** | Per-GB retrieval fees apply |
| **S3 Glacier Flexible Retrieval** (`GLACIER`) | Archive accessed ~once/year | **Minutes to hours** (1–5 min / 3–5 hr / 5–12 hr) | 99.999999999% | 99.9% | >= 3 | **90 days** | 40 KB metadata\* | Must restore before reading; per-GB retrieval fees ([Restoring Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)) |
| **S3 Glacier Deep Archive** (`DEEP_ARCHIVE`) | Lowest-cost archive accessed < once/year | **Hours** (12 hr / 48 hr) | 99.999999999% | 99.9% | >= 3 | **180 days** | 40 KB metadata\* | Must restore before reading; per-GB retrieval fees ([Restoring Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)) |
| **Reduced Redundancy** (`REDUCED_REDUNDANCY`) *(Legacy — not recommended)* | Noncritical, reproducible data | Milliseconds | 99.99% | 99.99% | >= 3 | None | None | Legacy class; use **S3 Standard** instead |

*\*For S3 Glacier Flexible Retrieval and S3 Glacier Deep Archive, each archived object incurs **40 KB** of metadata overhead (**8 KB** billed at S3 Standard + **32 KB** billed at the Glacier class).*

---

## S3 Intelligent-Tiering Tiers

Automatically moves objects across access tiers with **no retrieval fees**. Charges a small monthly monitoring/automation fee per object **>= 128 KB** (objects **< 128 KB** remain in Frequent Access and are not monitored).

```text
Automatic Instant-Access Tiers:
  Frequent Access (default)
    ──[30 days no access]──▶ Infrequent Access
    ──[90 days no access]──▶ Archive Instant Access

Optional Asynchronous Opt-In Tiers:
    ──[90–730 days]────────▶ Archive Access
    ──[180–730 days]───────▶ Deep Archive Access
```

---

## Restoring Archived Glacier Objects

Objects in **S3 Glacier Flexible Retrieval** and **S3 Glacier Deep Archive** cannot be read directly—you must submit a restore request (`RestoreObject`).

* Restoring creates a **temporary copy** in S3 Standard (or Reduced Redundancy) for your specified number of days while the archived copy remains in Glacier.

### Glacier Retrieval Speeds

| Storage Class | Expedited | Standard | Bulk |
| --- | --- | --- | --- |
| **S3 Glacier Flexible Retrieval** | **1–5 minutes** | **3–5 hours** | **5–12 hours** *(free)* |
| **S3 Glacier Deep Archive** | Not supported | **12 hours** | **48 hours** |

---

## S3 Lifecycle Rules

Automate cost optimization at the bucket, prefix, or object-tag level using two action types:

* **Transition Actions**: Move objects to cheaper storage classes over time.
  * Objects must stay in **S3 Standard** for at least **30 days** before transitioning to **Standard-IA** or **One Zone-IA**.
* **Expiration Actions**: Permanently delete current versions, noncurrent object versions, expired delete markers, or **incomplete multipart uploads** (e.g., abort after **7 days** to eliminate orphaned storage charges).

---

Source: [Using Amazon S3 Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)

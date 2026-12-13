# Amazon S3 Storage Classes

Source: [Using Amazon S3 Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)

| Storage Class | Designed For | Durability | Availability | AZs | Min Storage Duration | Min Billable Object Size | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **S3 Standard** (`STANDARD`) | Frequently accessed data with millisecond access | 99.999999999% | 99.99% | >= 3 | None | None | Default general-purpose class |
| **S3 Standard-IA** (`STANDARD_IA`) | Long-lived, infrequently accessed data (~once/month) with millisecond access | 99.999999999% | 99.9% | >= 3 | 30 days | 128 KB | Per-GB retrieval fees apply |
| **S3 Intelligent-Tiering** (`INTELLIGENT_TIERING`) | Data with unknown or changing access patterns | 99.999999999% | 99.9% | >= 3 | None | None | Per-object monitoring/automation fee; no retrieval fees; objects < 128 KB stay in Frequent Access tier ([Details](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html)) |
| **S3 One Zone-IA** (`ONEZONE_IA`) | Recreatable, infrequently accessed data | 99.999999999% | 99.5% | 1 | 30 days | 128 KB | Per-GB retrieval fees; not resilient to AZ loss |
| **S3 Express One Zone** (`EXPRESS_ONEZONE`) | Single-digit millisecond latency in a single AZ (Directory Buckets) | 99.999999999% | 99.99% | 1 | 1 hour | None | Stored in a single chosen Availability Zone |
| **S3 Glacier Instant Retrieval** (`GLACIER_IR`) | Long-lived archive data accessed ~once/quarter with millisecond access | 99.999999999% | 99.9% | >= 3 | 90 days | 128 KB | Per-GB retrieval fees apply |
| **S3 Glacier Flexible Retrieval** (`GLACIER`) | Archive data accessed ~once/year; retrieval in minutes to hours (Expedited 1–5 min, Standard 3–5 hr, Bulk 5–12 hr) | 99.999999999% | 99.9% | >= 3 | 90 days | 40 KB metadata\* | Must restore before reading; per-GB retrieval fees ([Restoring Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)) |
| **S3 Glacier Deep Archive** (`DEEP_ARCHIVE`) | Lowest-cost archive accessed < once/year; retrieval in hours (Standard 12 hr, Bulk 48 hr) | 99.999999999% | 99.9% | >= 3 | 180 days | 40 KB metadata\* | Must restore before reading; per-GB retrieval fees ([Restoring Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)) |
| **Reduced Redundancy** (`REDUCED_REDUNDANCY`) *(not recommended)* | Noncritical, reproducible data | 99.99% | 99.99% | >= 3 | None | None | Legacy; use S3 Standard instead |

*\*For S3 Glacier Flexible Retrieval and S3 Glacier Deep Archive, each archived object incurs 40 KB of metadata overhead (8 KB billed at S3 Standard + 32 KB billed at the Glacier class).*

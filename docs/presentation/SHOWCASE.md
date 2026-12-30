<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Hosting & Email for HostBill"></p>

# HiTechCloud Hosting & Email for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Hosting & Email from HiTechCloud, sold and managed inside HostBill.

Download: [PowerPoint](hitechcloud-hostbill-hosting-email-en.pptx) · [PDF](hitechcloud-hostbill-hosting-email-en.pdf)

## Web hosting and mailboxes on one invoice

| Before | With this project |
| --- | --- |
| Hosting and mailbox plans are opened by hand in a second portal | Create places the order and pays it from your credit |
| A failed payment can turn into a second order | Running Create again only pays the open invoice |
| Customers have no view of the plan behind the invoice | Mail filtering settings and plan details on the service page |

## What the HostBill module does

<img src="images/features-en.png" alt="Automatic ordering; Mail filtering; Plan details; Renewal; Clear suspension; Protected actions">

## From paid invoice to hosting and mail

<img src="images/flow-en.png" alt="Account activated → Order sent → Credit payment → Plan active">

## Files and required plugin

| Part | What it does |
| --- | --- |
| class.hitechcloud_hostingemail.php | Hosting module: lifecycle functions and product options |
| lib/HostingEmailGroup.php | Actions and product keywords of this group |
| user/ + templates/clientarea/ | Controller and template of the HiTechCloud widget on the service page |
| hitechcloud-hostbill-core | Required plugin: credentials, HTTP client, product import, cron sync, API log |

## Install on HostBill

1. Install and configure hitechcloud-hostbill-core
2. Unzip into the HostBill root and activate hitechcloud_hostingemail
3. Add an App connection and run Test connection
4. Import the products of this group from the core plugin

```bash
unzip hitechcloud-hostbill-hosting-email-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_hostingemail
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Check these before you sell

- **Core plugin required.** Install hitechcloud-hostbill-core first: HostBill on PHP 8.1 to 8.4
- **Terminate is a request.** Cancellation goes out for end of period or immediately and is reported as a request
- **Hosting reset not exposed.** The admin-only action that resets a hosting account is not available in HostBill in v0.1.0
- **No suspend in the API.** The HiTechCloud service keeps running and stays billed to you, even when HostBill shows it as suspended

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-hostbill-hosting-email-en.pdf)

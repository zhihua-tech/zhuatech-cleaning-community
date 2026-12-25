# ZhuaTech Cleaning Dispatch Community

[简体中文](README.md) · [English](README.en.md)

Cleaning reservations, shift-aware dispatch, fulfillment, and collection tracking. Maintained by [ZhuaTech](https://www.zhuatech.cn/en.html), Shanghai Rujing Zhihua Information Technology Co., Ltd.

## Preview the impact of a correction

Open /handover.html, load de-identified JSON, reconcile it, and choose a current record in the correction dialog. The ID stays fixed. Recompute the entire batch before applying. Inspect before/after reasons, affected neighbours, new issues and recovered rows. Export trial CSV separately. Editing any field invalidates the proposal; invalid values cannot be applied.

Confirm to update the current batch and recalculate against the unchanged pinned baseline. Undo restores only the previous input before another manual edit, import, check, reset or navigation. Changes remain in this page; no source system is updated. The comparison is not an approval or an identity assertion. See trialCorrection and test/handover.test.mjs.

## Dispatch overlap and travel buffers

Open `/handover.html` and load the example to inspect the field contract. The self-contained browser utility accepts a UTF-8 JSON array (1 MiB, 500 rows), filters exceptions and exports CSV. No API, persistence or operational side effects. Use authorized, de-identified input. Test with `node --test test/handover.test.mjs`.

**Evidence CSV.** Scheduling pairs per engineer with overlap minutes, prior travel allowance, actual gap and travel shortfall. Only current rows are used; for pairs, matching either end selects the whole pair once. Exports over 10,000 pairs are rejected instead of silently truncated.

**Recheck after changes:** Run the first batch, select **设为基线** and check a revised batch with the same scope. Filter by record ID, transition and current exceptions. Missing rows remain unverified and are never counted as recovered. CSV contains only the filtered rows. The baseline stays in memory until removed, both batches are cleared or the page is left.

## What it does

Book one-off or recurring visits, dispatch around shifts, complete a mobile checklist, handle acceptance or rework, and record off-platform collections.

The collection ledger records payments made off-platform; no online payment gateway is included.

![Example application page](docs/images/dispatch-lanes.png)

## Run locally

Use Java 21, Maven 3.9+, and Node.js 22.12+ (Node 24 recommended). In the project root:

```bash
npm --prefix frontend ci
npm --prefix frontend run build
mvn -f backend/pom.xml clean package
node scripts/start-local.mjs
```

Open [the local app](http://127.0.0.1:18961/). On an empty local database, the launcher generates the initial password for `admin` in `var/local/credentials.json`. Keep this file private. The frontend uses JavaScript, React, Vite, and Fusion Next; the Java backend uses Spring Boot, Spring JDBC, and Flyway. H2 is used for local evaluation, with MySQL 8.4 as the external database option. See the [API notes](docs/API.md) and [example settings](.env.example).

## License and commercial support

This is a **source-available** edition for individual, non-commercial learning, research, and technical exchange, not an OSI-approved open-source license. Commercial use requires prior written authorization. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

For commercial licensing, enterprise customization, integration, implementation, or private deployment:

- [ZhuaTech English website](https://www.zhuatech.cn/en.html)
- [han@zhuatech.cn](mailto:han@zhuatech.cn)
- [jack@zhuatech.cn](mailto:jack@zhuatech.cn)
- [WhatsApp: +86 17521234993](https://wa.me/8617521234993)

Copyright © 2026 Shanghai Rujing Zhihua Information Technology Co., Ltd.

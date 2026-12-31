# AnyRule Distribution

Public, machine-readable rule artifacts for Anywhere. Source code, generators,
tests, and review history remain in a separate private repository; this
repository contains only reviewed distribution files.

## Routing rules

- [Apple Podcasts](https://raw.githubusercontent.com/carolcheng520/anyrule-dist/main/rules/apple-podcasts.arrs) — assign the imported set to the intended proxy.
- [WeChat Ads Reject](https://raw.githubusercontent.com/carolcheng520/anyrule-dist/main/rules/wechat-ads.arrs) — use the file's reviewed REJECT action.

## MITM rules

- [WeChat Ads](https://raw.githubusercontent.com/carolcheng520/anyrule-dist/main/mitm/WeChatAds.amrs) — use with the WeChat Ads Reject routing rule.

## Tencent Sports Ad Block

**Current subscription** — [TencentSportsAdBlock.amod](https://raw.githubusercontent.com/carolcheng520/anyrule-dist/main/modules/TencentSportsAdBlock.amod).
Import this URL in Anywhere → Modules. Enable global MITM, the module and its
MITM rule set. The default mode is `conservative`. Refresh the module for
future updates.

If you are switching from the standalone rule, note your `mode` first and
select it again in the module. Disable the standalone rule and restart
Tencent Sports. The standalone rule takes precedence if both are enabled.

**Rollback only** — [TencentSportsAdBlock.amrs](https://raw.githubusercontent.com/carolcheng520/anyrule-dist/main/mitm/TencentSportsAdBlock.amrs)
is frozen and receives no updates. Keep it disabled. To roll back, disable
the module, enable the standalone rule and restart Tencent Sports.

## Installation and updates

MITM rules decrypt and modify matching HTTPS traffic. Review the hostnames
and rules before enabling them. Install only from the URLs above and make
sure the MITM certificate is trusted.

`main` is the mutable update channel. Each distribution commit records the
private source commit, its successful CI run, and the SHA-256 of every rule
artifact. Publication is performed only by the guarded `anywhere-ops` control
plane; web edits and manual file copies are outside the supported workflow.

Public readability does not grant a repository-wide open-source license. See
[NOTICE](NOTICE) for provenance and attribution.

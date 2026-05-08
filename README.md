# @yogyoung-code/ai-brand-kit

梅斯健康集团 AI 子品牌 React 组件库 — DeepEvidence / SeekEvidence / DeepInsight / Rapid Clinical Pulse 共享信任层与品牌资产。

> ⚠️ **Internal use only**. License: UNLICENSED. Access: restricted.
> 仅梅斯健康集团（HK:2415）内部产品使用。

## Installation

```bash
# Configure GitHub Packages registry (one-time)
echo "@yogyoung-code:registry=https://npm.pkg.github.com" >> ~/.npmrc
echo "//npm.pkg.github.com/:_authToken=YOUR_GITHUB_PAT" >> ~/.npmrc

# Install
npm install @yogyoung-code/ai-brand-kit@0.1.0
```

> ⚠️ **Early development phase** (v0.x.x). API may break between minor versions.
> Use exact version pinning: `"@yogyoung-code/ai-brand-kit": "0.1.0"` ✓
> Not `"^0.1.0"` ❌

## What's Inside

- **13 components**: PITLBadge / AIOBadge / VGIMark / NanoCitation / CoTIndicator / DiffView / Disclosure / Logo / Wordmark / EndorsementSignature / BrandScope / MasterBrandLogo / CoBrandLockup
- **11 token constants**: product primary colors / wordmark sizes / endorsement rules / RCP naming
- **12 master-brand SVG**: 4 variants × 3 compositions (default / reverse / mono-navy / mono-black × en / cn / full)
- **ESM + CJS + TypeScript types** · React 18 + 19 dual support

## Quick Start

```tsx
import {
  BrandScope,
  PITLBadge,
  NanoCitation,
  Logo,
} from '@yogyoung-code/ai-brand-kit';
import '@yogyoung-code/ai-brand-kit/styles.css';

export function App() {
  return (
    <BrandScope product="de">
      <Logo size="md" />
      <p>
        临床决策辅助 <PITLBadge /> 每条结论可验证 <NanoCitation index={1} />
      </p>
    </BrandScope>
  );
}
```

## Versioning & Governance

This package follows strict SemVer. Version policy is governed by the brand kit's `06a-npm-semver.md` (internal).

- **PATCH** (v0.1.0 → v0.1.1): bug fixes only · Tech Lead sign-off
- **MINOR** (v0.1.0 → v0.2.0): new components / tokens · Tech Lead + Sponsor sign-off
- **MAJOR** (v1.x → v2.0): breaking changes · 3-party sign-off + migration guide

See [CHANGELOG](https://github.com/yogyoung-code/ai-brand-kit/blob/main/CHANGELOG.md) for full history.

## Roadmap

- **v0.2.0** (60 days): a11y patch + motion patch + new components (Spinner / Skeleton / Toast / ProgressBar)
- **v1.0.0** (≥ 60 days): stable API promise
- **v2.0.0**: migration to `@medsci/ai-brand-kit` upon MSH org availability

## Support

Internal contact via #brand-updates Slack channel.

---

**梅斯健康集团** · Stock code 2415.HK · Brand kit v1.0 (locked 2026-05-05)

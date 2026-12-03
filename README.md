# GetCookies CMP - Google Tag Manager Template

A Google Tag Manager template for [GetCookies](https://getcookies.co), a Consent Management Platform (CMP) that helps make your use of cookies and online tracking compliant with GDPR, CCPA, and other privacy regulations.

## Features

- **Full Google Consent Mode v2 Support** - Sets default consent state before any tags fire
- **Real-time Consent Updates** - Instantly updates consent when users interact with the cookie banner via `window.__GetCookiesGTM`
- **All Consent Types Supported**:
  - `ad_storage` - Advertising cookies
  - `ad_user_data` - User data for advertising
  - `ad_personalization` - Personalized advertising
  - `analytics_storage` - Analytics cookies
  - `functionality_storage` - Functionality cookies
  - `personalization_storage` - Personalization cookies
  - `security_storage` - Security storage (always `granted`)
- **Consent Persistence & Expiry Validation** - Restores `getcookies_consent` from `localStorage` on return visits only when the stored `expiry` timestamp has not expired
- **Direct CDN Loader Injection** - Injects `https://api.getcookies.co/api/v1/widget/loader.js?id=<domainId>` with your configured Domain ID
- **URL Passthrough** - Preserves ad click information when cookies are denied
- **Ads Data Redaction** - Option to redact ad identifiers when consent is denied
- **Configurable Defaults** - Set default consent state per category

## Installation

### Step 1: Add the Template to GTM

1. In Google Tag Manager, go to **Templates** → **Tag Templates**
2. Search for **GetCookies CMP** in the Community Template Gallery, or click **New** → three-dot menu → **Import** and upload `template.tpl` (or download from `https://api.getcookies.co/api/v1/gtm-template/download`)
3. Click **Save**

### Step 2: Create a GetCookies Tag

1. Go to **Tags** → **New**
2. Click **Tag Configuration** and select **GetCookies CMP**
3. Enter your **Domain ID** (find this in your [GetCookies dashboard](https://getcookies.co) under Domains → Widget Configuration)
4. Keep **Enable Google Consent Mode v2** checked (recommended)
5. Click **Triggering** and add **Consent Initialization - All Pages**
6. Save the tag

### Step 3: Configure Your Tracking Tags

For each tracking tag (Google Analytics, Google Ads, Meta Pixel, etc.):

1. Open the tag
2. Click **Advanced Settings** → **Consent Settings**
3. Select **Require additional consent for tag to fire**
4. Add the appropriate consent types:
   - Google Analytics: `analytics_storage`
   - Google Ads: `ad_storage`, `ad_user_data`, `ad_personalization`
   - Meta Pixel: `ad_storage`, `ad_user_data`, `ad_personalization`
5. Save the tag

### Step 4: Publish

Click **Submit** in the top right to publish your changes.

## Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| Domain ID | Your GetCookies domain identifier (required) | - |
| Enable Google Consent Mode v2 | Integrate with Google's consent API | `true` |
| Wait for update | Milliseconds to wait for consent before firing tags | `500` |
| Redact ads data | Redact ad identifiers when consent denied | `dynamic` |
| URL passthrough | Pass ad click info via URL when cookies denied | `true` |
| Default consent states | Initial consent state per category | All `denied` |

## How It Works

1. **On Page Load**: If Consent Mode is enabled, the template immediately sets `url_passthrough` and all consent types to their default state (`denied` by default, `security_storage: 'granted'`) before any other tags can fire
2. **Check for Existing Consent**: Reads `getcookies_consent` from `localStorage` and restores consent only if valid categories are present and the stored `expiry` has not passed
3. **Display Banner**: Sets `window.__GETCOOKIES_DOMAIN_ID` and loads `https://api.getcookies.co/api/v1/widget/loader.js?id=<domainId>`
4. **User Interaction**: When the user accepts or customizes their consent, the widget invokes `window.__GetCookiesGTM.updateConsent` to update Google's consent state and `ads_data_redaction` in real-time
5. **Tags Fire Accordingly**: Tags with consent requirements only fire if the appropriate consent has been granted

## Template Permissions

The sandboxed GTM template requests only the permissions defined in `template.tpl`:

- **Inject Scripts** (`inject_script`): `https://api.getcookies.co/*`, `https://getcookies.co/*`, `https://getcookies.co/static/*`
- **Access Consent State** (`access_consent`): Read and write `ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage`, `functionality_storage`, `personalization_storage`, `security_storage`
- **Access Local Storage** (`access_local_storage`): Read-only access to `getcookies_consent`
- **Write Data Layer** (`write_data_layer`): `ads_data_redaction`, `url_passthrough`
- **Access Global Variables** (`access_globals`): Read and write `__GetCookiesGTM` and `__GETCOOKIES_DOMAIN_ID`
- **Logging** (`logging`): Debug console output in preview/debug mode only

## Support

- **Documentation**: [https://getcookies.co/help/gtm-installation](https://getcookies.co/help/gtm-installation)
- **Support**: [https://getcookies.co/support](https://getcookies.co/support)
- **Issues**: Please report issues in this repository's [Issues](../../issues) section

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.

Copyright 2024 GetCookies

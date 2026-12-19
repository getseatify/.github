## License management and software distribution

[Seatify](https://seatify.dev) issues license keys, validates them and delivers your installers and updates. It is made for desktop and mobile apps, CLI tools, plugins, self-hosted software and more.

**[Get started](https://app.seatify.dev)** · **[Documentation](https://seatify.dev/docs/)** · **[Pricing](https://seatify.dev/pricing/)**

<a href="https://seatify.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://seatify.dev/images/hero-dashboard-dark.webp">
    <img src="https://seatify.dev/images/hero-dashboard-light.webp" alt="The Seatify dashboard shows active licenses, devices, seats, license events and license status.">
  </picture>
</a>

### Features

- **Licensing models.** Sell subscriptions, perpetual licenses, trials, seats, floating devices and prepaid keys.
- **Perpetual fallback.** When a subscription ends, the customer can keep using the versions released before the expiry date.
- **Offline validation.** Your application checks a signed license file without a network.
- **Signed responses.** Every response from the License API and the Distribution API is signed. Your application verifies it with a public key, so a fake server cannot unlock your software.
- **Feature unlocks.** A policy or a single license decides which features your application unlocks.
- **Releases and updates.** Seatify stores your installers and gives each customer only the versions that their license allows.

### Connect your application

| API | Use |
| --- | --- |
| [License API](https://seatify.dev/docs/license-api/) | Your application checks its license on the device of the customer. |
| [Distribution API](https://seatify.dev/docs/distribution-api/) | Your application checks for updates, and your download page links to your installers. |
| [Management API](https://seatify.dev/docs/management-api/) | Your backend creates and updates customers and licenses, and your CI publishes releases. |

### SDKs

| SDK | Platforms |
| --- | --- |
| [Swift](https://github.com/getseatify/seatify-swift) | macOS and iOS |

For another language, call the APIs directly. The guides have examples for curl, Swift, C#, Go and JavaScript.

### Guides

- [Add licensing to your application](https://seatify.dev/docs/guides/licensing/add-your-application/)
- [Create licenses from Stripe payments](https://seatify.dev/docs/guides/payments/stripe/)
- [Create licenses with Zapier, Make or n8n](https://seatify.dev/docs/guides/automation/)
- [Publish a release from CI](https://seatify.dev/docs/guides/releases/publish-from-ci/)
- Deliver updates with [Sparkle](https://seatify.dev/docs/guides/updaters/sparkle-updates/), [WinSparkle](https://seatify.dev/docs/guides/updaters/winsparkle-updates/), [Tauri](https://seatify.dev/docs/guides/updaters/tauri-updates/) or [Electron](https://seatify.dev/docs/guides/updaters/electron-updates/)

Do you need help? Visit the [support page](https://seatify.dev/support/).

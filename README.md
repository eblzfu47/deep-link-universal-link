# deep link vs universal link: What Actually Opens the App, What Fails Without It, and When LinkTwin Is Worth Paying For

A **deep link** is the broad idea: a link that takes someone to a specific screen or piece of content inside an app, rather than dropping them on its home screen. A **universal link** is Apple’s verified version of that idea for iOS. It uses an ordinary HTTPS web address and opens the app when appropriate, or the website when the app is unavailable.

The confusion usually comes from people using “deep link” in two different ways. In the strict sense, a universal link **is** a deep link. In everyday development conversations, “deep link” often means a custom-scheme link such as `myapp://product/123`, which is then contrasted with a universal link such as `https://example.com/product/123`. Knowing which meaning is being used resolves most of the argument.

For an app owner publishing links to the public, the practical choice is rarely universal links alone. Use universal links on iOS and Android App Links on Android, with a sensible web page behind the same URL. Custom schemes remain useful for development and specific app-to-app integrations, but make a fragile default for ads, emails, QR codes, and shared links.

| Option | What the link looks like | App installed | App not installed | Main risk |
| --- | --- | --- | --- | --- |
| Custom URI scheme | `myapp://product/123` | Can open a specific screen | Fails; no built-in web destination | Another app can claim the same scheme |
| Universal Link | `https://yourdomain.com/product/123` | Can open the iOS app directly | Opens the website in Safari | Domain setup, user behavior, or another app’s browser can prevent the app open |
| Android App Link | `https://yourdomain.com/product/123` | Can open the Android app without a chooser | Opens the website | Verification or manifest configuration can fail |
| Routing or deep-link service | Usually an HTTPS link controlled by the service | Routes according to device and context | Uses its configured web or store fallback | It does not remove the need for app-side setup |

If you are trying to link to an app you do **not** own, such as Spotify, YouTube, Amazon, or Instagram, you cannot create that company’s universal links yourself. The association must exist between the app and a domain its owner controls. In that situation, a routing tool is often the realistic option. [LinkTwin’s deep-link generator and plans](https://linktw.in/?ref=647817) are aimed at that problem, and its pricing and limitations deserve a closer look before you commit.

## How a universal link actually works

A universal link looks like a normal website URL because it is one. The app-open behavior comes from a verified relationship between three things: the domain, the website files on that domain, and the app.

On the app side, you enable **Associated Domains** in Xcode and add an `applinks:` entry for the relevant domain. The entitlement is named `com.apple.developer.associated-domains`. In other words, the app declares that it handles links associated with that domain.

On the web side, you host an `apple-app-site-association` file, normally shortened to **AASA**. It is a JSON file that tells Apple which app or apps may handle particular URLs on that domain. The universal-link configuration lives under the `applinks` section.

When a user taps a matching link, iOS checks the association and the app’s routing configuration. If everything matches and the app is installed, iOS can open the content directly without first loading Safari. If the app is not installed, the same HTTPS address opens as a website. That fallback is not a redirect script you have written; it follows naturally from the link being a real web URL.

Universal links arrived with iOS 9. Their behavior still depends on the iOS version, the context in which the link is opened, and what the user has previously chosen, so a successful test in one situation is not proof that every situation works.

### The setup steps that cannot be skipped

1. **Enable Associated Domains for the app target.** Add the relevant `applinks` domain.
2. **Host the AASA file on your domain.** Serve it correctly as JSON, without broken redirects or server configuration that prevents retrieval.
3. **Implement URL routing in the app.** Receiving a universal link and handling it correctly are separate jobs. Parse its path and parameters, then open the intended screen. The exact integration point depends on your app’s UIKit, SwiftUI, app-delegate, or scene-delegate architecture.
4. **Provide a useful web page at the same URL.** This is your fallback, not an afterthought. It can present the content, explain the app, and offer a sensible installation path.
5. **Test on real iPhones.** Domain association, installation state, cached verification, and user settings can make device behavior differ from a simulator or local development environment.

Apple’s development infrastructure can fetch the association through its own systems, so local-only testing has additional wrinkles. Apple documents alternate associated-domain modes, including `developer`, for particular development situations. Treat those as development tools rather than a substitute for testing the production domain and production configuration.

### Why a universal link opens the website instead of the app

When this happens, the link itself is not necessarily broken. Common explanations include:

- The AASA file is missing, malformed, served with the wrong response, or unreachable during verification.
- The domain in the app entitlement does not match the domain being tested.
- The app’s URL handler does not route the received URL to the intended screen.
- iOS has cached an earlier verification result, making a corrected configuration slow to validate.
- The user pasted the URL into Safari’s address bar rather than tapping it in a context iOS treats as a link navigation.
- A long-press and Open action leads to the web destination instead.
- The user previously chose to open that domain in Safari.
- Instagram, TikTok, or another app loads the destination inside its own webview, intercepting the navigation before the operating system handles it as expected.

That last point matters enormously for creators. A universal link is dependable infrastructure, not a promise that it will escape every social app’s in-app browser. JavaScript redirect chains are a poor repair: they are brittle, and Apple has restricted the old custom-scheme redirection tricks. If fallback is needed, build a clear web page, an appropriate smart banner or install prompt, and a tested “open the app” flow.

One more measurement issue catches marketing teams by surprise. A link that opens the app immediately may never load the web page or pass through the redirect chain your email and analytics tools expect. Plan attribution in the app and at your routing layer rather than assuming a browser click report will capture the whole journey.

## Android’s equivalent is an App Link

The closest comparison is **Android App Links**, available from Android 6 onward. They also use ordinary HTTP or HTTPS URLs and web fallback, but their verification mechanism is different.

For App Links, Android uses **Digital Asset Links** statements hosted on your website. In the standard setup:

1. The app’s manifest declares URL intent filters with `android:autoVerify="true"`.
2. When the app is installed, Android retrieves `assetlinks.json` from the website.
3. Android checks the file and confirms that `sha256_cert_fingerprints` matches the app’s signing certificate.
4. Verified matching links can open the app directly without showing the disambiguation dialog.
5. If the app is not installed, users go to the website content.

The intent filter’s scheme configuration matters. Android’s documentation specifically warns against mixing in unrelated schemes, which can prevent verification. HTTP traffic should be handled appropriately so it can delegate to HTTPS.

Subdomains deserve their own check. `www.example.com` and `mobile.example.com` are treated as separate hosts for Digital Asset Links verification. If both appear in your intent filters, each host needs a valid `assetlinks.json`; placing the file only on the root domain is not enough.

Android 15 and later also support newer dynamic-link capabilities, including additional rules in the Digital Asset Links statement and periodic re-fetching on supported devices with Google services. You do not need those features for a conventional App Link, but they are relevant if you want server-side rules to evolve without requiring every change to ship through an app update.

Many teams use one HTTPS URL structure for their website, universal links, and App Links. That is possible, but it does **not** mean one configuration covers both platforms. Each platform still needs its own verification and app routing.

## Where custom URI schemes still make sense

A custom scheme is easy to add: register something like `myapp` with the operating system, then handle paths such as `myapp://product/123`. You do not need a public domain, hosted association file, or cryptographic domain verification.

That simplicity is genuinely useful while building and testing the part of your app that maps URLs to screens. You can confirm that product 123 opens the correct product view before spending time debugging domain infrastructure. Custom schemes can also serve as a controlled fallback in specific integrations, and some app-to-app workflows deliberately use them.

Their weaknesses are just as concrete:

- **There is no native web fallback.** Without the app, the link has nowhere useful to go. Depending on the context, the user may see an error or simply get no result.
- **The scheme is not tied to your domain.** There is no central guarantee that nobody else will register `myapp://`. Another app claiming the same scheme can produce a chooser or, in unfavorable cases, intercept traffic.
- **Contexts vary.** Browsers, messaging apps, and in-app webviews do not all treat custom schemes the same way.
- **Developer-installed bias hides the problem.** A team testing on phones that already have its app installed may see a 100% success rate. Real users without the app encounter the failure immediately.

Use custom schemes for internal testing, development builds, and cases where you control the environment. Do not make a bare `myapp://` URL the only destination behind a public referral campaign. A marketing click that ends in an error is a conversion you have already paid for and then discarded.

If you need to choose between custom schemes and universal links for public iOS traffic, choose universal links. Their domain ownership, HTTPS format, and web fallback solve the two largest problems with custom schemes.

## Deep links do not automatically survive app installation

A standard deep link, universal link, or App Link assumes the app is already installed. The usual fallback for a new user is a web page or an app-store destination.

Suppose that new user taps a link for `product/123`, goes to the App Store, installs the app, and opens it. The first launch may still land on the home screen. The store detour did not carry your application’s destination state for you.

**Deferred deep linking** addresses that gap. It preserves the intended destination and often campaign attribution context when the link is first tapped, then retrieves and matches that context when the app first launches. The new user can arrive at product 123 instead of starting over.

That capability requires more than a universal link. Something must remember the pre-install intent and reliably connect it to the post-install open. If your links are mainly used by existing app users, you may not need deferred deep linking. If you run paid acquisition, referrals, influencer campaigns, or onboarding campaigns where recipients often lack the app, it belongs near the top of your requirements list.

## Where LinkTwin fits—and where it cannot help

LinkTwin is best understood as a link-generation and routing layer, not a replacement for configuring universal links or App Links inside an app you own.

Its stated job is to take a normal web link and produce formats suitable for different phones and apps while retaining the web version as a fallback. LinkTwin says its generator supports **100+ apps**, including YouTube, Spotify, Apple Music, Amazon, Instagram, TikTok, X, LinkedIn, Pinterest, SoundCloud, Twitch, and podcast apps. It also advertises smart fallback, click tracking, QR codes, and support for getting people out of browsers such as Instagram’s and into the relevant app.

That makes it relevant to a different buyer from the iOS developer reading Apple’s Associated Domains documentation:

- An app owner controls the app and its domain. Configure universal links and App Links natively. A routing service can sit in front of them to handle campaign URLs, device detection, store routing, and analytics, but it cannot perform that on-device association for you.
- A creator, seller, affiliate, or marketer linking to third-party apps does not control Spotify’s app or domain. Native universal-link setup is not available to that person. A service such as LinkTwin is the more practical category to evaluate.
- A team that only needs links opened by existing users inside a controlled environment may not need to pay for a routing service at all.

Full disclosure: the LinkTwin links in this article are affiliate links. If you buy through them, I may earn a commission, at no extra cost to you. The recommendation below is narrower than “everyone should buy it”: LinkTwin is worth considering when its routing and browser-handling features match links you already need to publish.

If that describes your situation, you can [👉 create LinkTwin deep links and start on the free plan](https://linktw.in/?ref=647817). Start with links from the environments that currently fail, especially Instagram or TikTok, rather than testing only in Safari on a phone that already has every target app installed.

## LinkTwin pricing: what to verify before paying

LinkTwin’s pricing page states that every plan includes short links and a bio page. The following figures and terms are stated by LinkTwin; where a complete tier-by-tier price is not stated here, it is not estimated.

| Plan or pricing tier | Price and billing | Important limits and differences | Link |
| --- | --- | --- | --- |
| **Free** | Free | 10 links and 500 clicks per month; deep links for 100+ apps, click tracking, smart fallback, A/B testing, and retargeting pixels are stated as included; no credit card required. At the monthly click limit, links stop redirecting until the next cycle or an upgrade. | [ Start with LinkTwin Free](https://linktw.in/?ref=647817) |
| **Paid plans** | Paid plans start at **$14 per month, billed yearly**. That is the starting price, not a claim that every tier costs $14 or that monthly billing costs $14. | Unlimited clicks on paid plans; click analytics by country, device, app, and source; QR code generator; A/B testing and retargeting pixels on every plan. Higher tiers add features and allowances. | [ View LinkTwin’s current paid plans](https://linktw.in/?ref=647817) |
| **Medium plan and higher** | Confirm the current tier price on the live plan cards before checkout | LinkTwin states that **custom domains start from the Medium plan**. If a branded domain is essential, do not assume the entry paid tier includes it. | [ Check whether Medium includes what you need](https://linktw.in/?ref=647817) |

The distinction between “unlimited clicks” and “unlimited links” is worth keeping straight. Paid plans are described as having unlimited clicks; that statement does not mean every paid tier has identical link counts or every feature.

Custom domains can matter for trust and brand consistency, but they do not magically turn LinkTwin’s domain into the domain of a third-party app. Your own universal-link association is still your responsibility.

### Cancellation, traffic spikes, and refunds

Several terms reduce the risk of trying the service:

- There are **no contracts**. You can upgrade, downgrade, or cancel at any time.
- After cancellation, the account moves to the Free plan. Your links remain online within the free plan’s limits, though the LinkTwin badge returns and paid features pause.
- Paid plans include a **7-day money-back guarantee**, provided you ask within seven days of purchase and have used no more than **2,000 clicks**. LinkTwin states that it refunds 100% under those conditions.
- LinkTwin says it preserves **affiliate tags and UTM parameters** unchanged. This matters for affiliate publishers and campaign reporting, but you should still verify that your own analytics platform receives the parameters in the format you expect.

The refund window is short. Do not buy a yearly-billed plan, leave the integration untouched for two weeks, and expect the guarantee to apply later. Test it immediately with representative traffic.

The free plan’s 500-click monthly ceiling also deserves respect. It is suitable for validation, not necessarily for a campaign expected to go viral. Once the allowance is exhausted, free links stop redirecting until the next cycle or an upgrade. If a campaign’s timing is unpredictable, calculate what an interruption would cost before deciding whether to remain on Free.

LinkTwin also makes one notably specific claim about social apps: links are designed to work inside Instagram’s browser, and on TikTok the process can take **two taps**, with LinkTwin showing users which taps to take. Two taps is not identical to a frictionless, instant app open. For your own audience, test the complete journey on the devices and social apps that actually generate your traffic.

You can [👉 review the live pricing cards and refund terms on LinkTwin](https://linktw.in/?ref=647817) before entering payment details. Confirm the billing cadence shown at checkout, especially because the advertised starting price is billed yearly.

## Choosing the right setup without overbuilding

For a **public campaign for your own app**, use verified links as the foundation. Universal links for iOS and App Links for Android give you domain verification and web fallback. Put a routing layer in front only if it solves a problem you actually have, such as one campaign URL across devices, store fallback, analytics, or handling social in-app browsers.

For an **internal app or early development build**, custom schemes are reasonable. They are fast to configure and make routing tests straightforward. Add domain verification before treating your links as public infrastructure.

For **deferred onboarding and install attribution**, add deferred deep linking. A universal link alone will not preserve “product 123” across an app-store installation.

For **links to apps you do not own**, skip the fantasy of generating Spotify’s or Instagram’s universal links from your own domain. Compare tools built for third-party app routing. LinkTwin’s free allowance is enough to test whether its smart fallback, UTM preservation, and in-app-browser behavior solve your real failure cases. Paid plans become easier to justify when you need more than 10 links, expect more than 500 clicks per month, or cannot tolerate links pausing at the free limit. [👉 Test your real links with LinkTwin before upgrading](https://linktw.in/?ref=647817).

## Frequently asked questions

### Is a universal link a deep link?

Yes. A universal link is a specific type of deep link on iOS. “Deep link” is the general destination concept; universal link is one verified implementation. Android App Links are the comparable mechanism on Android.

### Is a deep link the same thing as `myapp://`?

Not necessarily. A custom-scheme URL is one kind of deep link. People often say “deep link” when contrasting that format with universal links, but the broader term also includes universal links, App Links, and deferred deep-linking flows.

### What happens if someone does not have the app?

A universal link or App Link can open the corresponding web page because the destination is a real web URL. A raw custom-scheme link has no built-in fallback and can simply fail. Neither of these automatically provides deferred deep linking after installation.

### Can I create a universal link for another company’s app?

No. The app owner must configure the app’s associated-domain entitlement and host the relevant AASA file on its domain. You can publish their links or use a third-party routing tool, but you cannot create their native app-domain association yourself.

### Do I need JavaScript for universal links?

No. iOS handles universal links through the verified association between your domain and app. JavaScript redirects are not a replacement for the AASA file, the Associated Domains entitlement, and correct URL handling inside the app.

### Why does my universal link work in a message but fail from Instagram?

The context is different. Instagram may open the link in its own webview rather than giving iOS a normal external-link navigation. Universal links also have user-behavior edge cases outside social apps, so test both a native browser context and every in-app browser that matters to your audience.

### Can I use one URL for web, iOS, and Android?

Yes. A single HTTPS URL structure can support your website, universal links, and App Links. You still need the AASA file and iOS app configuration for Apple’s platform, plus `assetlinks.json` and Android manifest configuration for App Links.

### Does LinkTwin replace universal-link setup?

No. LinkTwin can generate and route links, provide web fallback, and help with cross-platform campaigns. The seamless native app open still depends on the target app and its domain being correctly configured. That division of labor is exactly why LinkTwin makes more immediate sense for linking to third-party apps than as a shortcut around your own app’s engineering work.

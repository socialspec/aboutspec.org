---
layout: docs
title: Documentation
description: "Make your about page portable. Built on Markdown and the web."
visibility: unlisted
---

## Standards {#standards}

The SocialSpec project is a documentation initiative.
Our motto is <mark>documentation _first_, open source software _second_</mark>.
In other words, we would rather document conventions that leverage existing open standards than invent new ones.

AboutSpec builds on the following open standards.

**Well-Known URIs**
: AboutSpec uses Well-Known URIs (RFC 8615) to make discovery predictable.

  <learn-more ht-block href='https://www.rfc-editor.org/rfc/rfc8615'></learn-more>

**Markdown**
: AboutSpec uses Markdown for profile content.

  <learn-more ht-block href='https://daringfireball.net/projects/markdown/'></learn-more>

## Specification {#specification}

### For Publishers {#publishers}

From personal websites to CMS platforms: publish a small file on your existing website.

#### Requirements {#publishing-requirements}

1.  Create an `about.md` file and write your profile using [Markdown](https://daringfireball.net/projects/markdown/), including links and images

2.  Publish it at `/.well-known/about.md`

#### Example {#publishing-example}

```markdown
# About Jordan

I’m an outdoor enthusiast, photographer, and writer.

Find my work at [jordandoe.com](https://jordandoe.com).
```

#### Recommendations {#publishing-recommendations}

<details-list name='publishing-recommendations'>

Allow [cross-origin requests (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
: Serve the file with the `Access-Control-Allow-Origin: *` HTTP response header so web apps can retrieve the Markdown file using client-side JavaScript.

  ```plaintext
  Access-Control-Allow-Origin: *
  ``` 

Serve the file with the `Content-Type: text/markdown` HTTP response header
: Providing Content-Type headers helps applications reliably identify and process Markdown files.

  ```plaintext
  Content-Type: text/markdown; charset=utf-8
  ```

Use absolute URLs for links and images
: Absolute URLs including scheme, hostname, and path ensure that links and images work when your profile is displayed in other applications.

  ```markdown
  [My website](https://jordandoe.com/)
  ![Profile photo](https://jordandoe.com/images/profile.jpg)
  ```

Use the [CommonMark](https://commonmark.org/) dialect
: CommonMark provides a broadly compatible Markdown dialect that helps your profile render consistently across applications.

</details-list>

### For Subscribers {#subscribers}

From RSS feed readers to next-generation social experiences: use the AboutSpec API to present richer profiles.

#### Requirements {#subscribing-requirements}

1.  Fetch `/.well-known/about.md` with an HTTP GET request

2.  Parse the response with a standard Markdown library

#### Example {#subscribing-example}

```plaintext
GET https://jordandoe.com/.well-known/about.md
Accept: text/markdown
```

#### Recommendations {#subscribing-recommendations}

<details-list name='subscribing-recommendations'>

Accept Markdown regardless of its HTTP `Content-Type` header
: HTTP `Content-Type` headers may be missing, or may contain unexpected values.
  Processing valid Markdown regardless of `Content-Type` headers will provide a more reliable discovery experience for end users.

Render Markdown safely
: Treat profile content as untrusted. 
  When converting Markdown to HTML, sanitize the resulting HTML before displaying it.
  
  * [HTML sanitization](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html#html-sanitization) (@owasp.org)
  * [HTML Sanitizer API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API) (@developer.mozilla.org)
  * [Cross-Site Scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) (@developer.mozilla.org)

Resolve relative links and image paths
: Resolve relative links and image paths against the source document URL.

Support the [CommonMark](https://commonmark.org/) dialect
: The CommonMark [Markdown dialect](https://www.rfc-editor.org/rfc/rfc7764) provides a consistent baseline for rendering profiles.

Display the content in an About tab or another profile view
: Present profile content in a way that will be familiar to users of popular social media apps.

</details-list>

## Apps {#apps}

Apps and publishing platforms with support for AboutSpec.

**Micro.blog**
: Publishes AboutSpec profile content through its SocialSpec integration.

  <learn-more ht-block href='https://help.micro.blog/t/socialspec/4507'></learn-more>

**WordPress (Plugin)**
: The SocialSpec plugin publishes this API from a WordPress website.

  <learn-more ht-block href='https://github.com/pfefferle/wordpress-socialspec/'></learn-more>

**Social Browser**
: The Social Browser (@sodir.org) profile browser supports AboutSpec. 

  <learn-more ht-block href='https://sodir.org'></learn-more>

Know another app that supports AboutSpec? [Suggest an addition](https://github.com/socialspec/aboutspec.org/issues).

## FAQ {#faq}

Frequently asked questions about the AboutSpec API.

<details-list name='faq'>

**What is this?**
: AboutSpec is part of the [SocialSpec](https://socialspec.org) family of APIs for social engagement on the world wide web.
  Each of the SocialSpec APIs can be implemented independent of one another. 
  They are single-purpose, single-file, and single-request APIs.

**Why Markdown?**
: Markdown is a document format created by [John Gruber](https://daringfireball.net) for _writing for the web_.
  While not strictly an open standard (yes, we know), it is almost ubiquitously supported by static site generators and content management systems.
  As such, many websites can use their `/about` page source content for AboutSpec.

**What's wrong with my /about page?**
: Nothing!
  About pages are nearly ubiquitous for a reason - they help us tell our stories.
  That HTML content remains useful to your website visitors, but it's not easily consumable by third-party apps that want to display information about your website.
  Making your about page content available in a format that is more easily processed by third-party applications helps your story travel further. 

**Why `/.well-known/about.md`?**
: Well-known URIs provide predictable discovery endpoints.
  Learn more about [why the SocialSpec APIs use well-known URIs](https://socialspec.org/news/why-well-known-uris/) on the SocialSpec news feed.

**Why isn't CORS required?**
: Native apps and server-side applications can retrieve the Markdown file without CORS.
  Allowing CORS enables web apps to retrieve the file using client-side JavaScript.

</details-list>

Have a question that isn’t answered here? [Ask us on GitHub](https://github.com/socialspec/aboutspec.org/issues).

## Troubleshooting {#troubleshooting}

<!-- Start with the validator to inspect what your website publishes, then check these common implementation issues. -->
<!-- [Start with the validator](https://socialspec.org/validator) -->

Coming soon.

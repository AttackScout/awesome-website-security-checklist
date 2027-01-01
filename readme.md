# Awesome Website Security Checklist [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Free tools and guides to check what anyone on the Internet can see of a website: headers, TLS, email authentication, DNS, subdomains and exposed files.

Everything listed here works on public information, without an account on the target. Use these tools on sites you own or are allowed to test.

## Contents

- [Checklist](#checklist)
- [Security headers](#security-headers)
- [TLS and certificates](#tls-and-certificates)
- [Email authentication](#email-authentication)
- [DNS and DNSSEC](#dns-and-dnssec)
- [Subdomains and takeover](#subdomains-and-takeover)
- [security.txt and disclosure](#securitytxt-and-disclosure)
- [robots.txt](#robotstxt)
- [Exposed files](#exposed-files)
- [All-in-one scanners](#all-in-one-scanners)
- [Continuous checks in CI](#continuous-checks-in-ci)
- [Standards and references](#standards-and-references)

## Checklist

A short order of work. Each step has its own section below.

**1. TLS.** HTTPS everywhere, a trusted certificate, automatic renewal, TLS 1.2 and 1.3 only.

**2. Headers.** `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy` and a framing policy.

**3. Email.** SPF, DKIM and DMARC moving to `p=reject`, also on domains that send no email.

**4. DNS.** No dangling record pointing to a deleted cloud resource.

**5. Disclosure.** A `/.well-known/security.txt` with a contact.

**6. Exposed files.** No readable `.git`, `.env`, backups or debug pages.

**7. CI.** The same checks on every deploy, so a release cannot silently undo them.

## Security headers

- [Security Headers](https://securityheaders.com/) - Grades the HTTP response headers of any URL and explains each missing one.
- [MDN HTTP Observatory](https://developer.mozilla.org/en-US/observatory) - Mozilla's scanner for headers, cookies and redirections, with a score and fixes.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/) - Finds bypasses in a Content Security Policy.
- [csp-evaluator](https://github.com/google/csp-evaluator) - Library behind CSP Evaluator, usable in your own tooling.
- [Report URI tools](https://report-uri.com/home/tools) - Free analysers and builders for CSP, HSTS, Permissions Policy and other headers.
- [HSTS Preload List](https://hstspreload.org/) - Checks a domain's eligibility for, and submits it to, the browser HSTS preload list.
- [Permissions Policy generator](https://www.permissionspolicy.com/) - Builds a `Permissions-Policy` header feature by feature.
- [content-security-policy.com](https://content-security-policy.com/) - Reference of every CSP directive with examples.
- [shcheck](https://github.com/santoru/shcheck) - Command line checker for security headers.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) - Recommended values for each security header, and which ones to remove.
- [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) - Short guide to the headers that matter.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) - How to write and roll out a CSP.
- [MDN Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) - Reference documentation for the header.
- [web.dev security headers](https://web.dev/articles/security-headers) - Quick reference of headers that protect a site, with examples.

## TLS and certificates

- [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) - In-depth public TLS configuration test with a grade.
- [testssl.sh](https://github.com/testssl/testssl.sh) - Command line TLS and cipher tester, no dependency beyond bash and OpenSSL.
- [SSLyze](https://github.com/nabla-c0d3/sslyze) - Fast TLS scanner as a Python library and CLI.
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/) - Ready configuration for nginx, Apache, HAProxy and others.
- [Mozilla Server Side TLS](https://wiki.mozilla.org/Security/Server_Side_TLS) - Rationale behind the modern, intermediate and old profiles.
- [SSL and TLS Deployment Best Practices](https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices) - Qualys guide to certificates, protocols and ciphers.
- [crt.sh](https://crt.sh/) - Search Certificate Transparency logs for every certificate issued for a domain.
- [Let's Encrypt documentation](https://letsencrypt.org/docs/) - Free certificates and how renewal works.
- [Certbot](https://certbot.eff.org/) - Client that obtains and renews Let's Encrypt certificates.
- [badssl.com](https://badssl.com/) - Test subdomains with broken TLS setups, to check how clients react.
- [CheckTLS](https://www.checktls.com/) - Tests TLS on the mail servers of a domain.
- [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html) - Server and client side TLS guidance.
- [OWASP HSTS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html) - How to deploy HSTS safely.

## Email authentication

- [Learn DMARC](https://www.learndmarc.com/) - Interactive walk-through of SPF, DKIM and DMARC on a real message.
- [dmarcian DMARC Inspector](https://dmarcian.com/dmarc-inspector/) - Looks up and explains a domain's DMARC record.
- [MxToolbox DMARC lookup](https://mxtoolbox.com/dmarc.aspx) - Checks the DMARC record and its syntax.
- [MxToolbox SPF lookup](https://mxtoolbox.com/spf.aspx) - Checks the SPF record, including the 10 lookup limit.
- [EasyDMARC DMARC lookup](https://easydmarc.com/tools/dmarc-lookup) - Free DMARC record checker.
- [Kitterman SPF validator](https://www.kitterman.com/spf/validate.html) - Validates SPF syntax and tests a sender against a record.
- [mail-tester](https://www.mail-tester.com/) - Send a message and get SPF, DKIM, DMARC and content scores.
- [DKIM Validator](https://dkimvalidator.com/) - Send a message and see whether its DKIM signature verifies.
- [checkdmarc](https://github.com/domainaware/checkdmarc) - Python CLI that validates SPF, DMARC, MTA-STS and BIMI records.
- [parsedmarc](https://github.com/domainaware/parsedmarc) - Parses DMARC aggregate and forensic reports into JSON, CSV or Elasticsearch.
- [trustymail](https://github.com/cisagov/trustymail) - CISA scanner for SPF, DMARC and STARTTLS on many domains at once.
- [DMARC.org overview](https://dmarc.org/overview/) - How DMARC works, from the organisation behind it.
- [NCSC email security and anti-spoofing](https://www.ncsc.gov.uk/collection/email-security-and-anti-spoofing) - UK government guidance, step by step.
- [CISA BOD 18-01](https://www.cisa.gov/news-events/directives/bod-18-01-enhance-email-and-web-security) - US federal directive requiring DMARC `p=reject` and HTTPS.

## DNS and DNSSEC

- [DNSViz](https://dnsviz.net/) - Visualises the DNSSEC chain of trust and DNS errors of a zone.
- [Verisign DNSSEC Analyzer](https://dnssec-analyzer.verisignlabs.com/) - Step by step DNSSEC validation report.
- [Zonemaster](https://zonemaster.net/) - Full DNS delegation and zone quality test.
- [whatsmydns.net](https://www.whatsmydns.net/) - Checks DNS propagation from resolvers around the world.
- [MxToolbox SuperTool](https://mxtoolbox.com/SuperTool.aspx) - DNS, MX, blocklist and record lookups in one place.
- [dnsx](https://github.com/projectdiscovery/dnsx) - Fast multi-purpose DNS toolkit for many records and hosts.

## Subdomains and takeover

- [can-i-take-over-xyz](https://github.com/EdOverflow/can-i-take-over-xyz) - Which cloud services allow a subdomain takeover, and how to tell.
- [subfinder](https://github.com/projectdiscovery/subfinder) - Passive subdomain discovery from public sources.
- [OWASP Amass](https://github.com/owasp-amass/amass) - Attack surface mapping and subdomain enumeration.
- [assetfinder](https://github.com/tomnomnom/assetfinder) - Finds related domains and subdomains from public sources.
- [Sublist3r](https://github.com/aboul3la/Sublist3r) - Subdomain enumeration with search engines and passive sources.
- [DNSDumpster](https://dnsdumpster.com/) - Web based DNS reconnaissance and host mapping.
- [dnsReaper](https://github.com/punk-security/dnsReaper) - Detects subdomain takeover candidates in DNS zones.
- [subjack](https://github.com/haccer/subjack) - Checks a list of subdomains for takeover.

## security.txt and disclosure

- [securitytxt.org](https://securitytxt.org/) - Explains `security.txt` and generates one.
- [security-txt](https://github.com/securitytxt/security-txt) - Source of the specification and its tooling.
- [disclose.io](https://disclose.io/) - Templates for a safe harbour vulnerability disclosure policy.
- [diodb](https://github.com/disclose/diodb) - Open database of vulnerability disclosure programs.

## robots.txt

- [Google robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro) - What `robots.txt` does, and why it is not access control.
- [robotstxt](https://github.com/google/robotstxt) - Google's robots.txt parser and matcher library.
- [robots.txt Validator and Testing Tool](https://technicalseo.com/tools/robots-txt/) - Tests a URL against a `robots.txt`.

## Exposed files

These tools look for private files. Use them on your own site only, or with the owner's written agreement: without it, this can be an offence (in France, article 323-1 of the Penal Code).

- [GitTools](https://github.com/internetwache/GitTools) - Finds and extracts websites with an exposed `.git` directory.
- [git-dumper](https://github.com/arthaud/git-dumper) - Downloads a Git repository left on a web server, to measure the leak.
- [SecLists](https://github.com/danielmiessler/SecLists) - Word lists of common sensitive paths, backups and configuration files.
- [ffuf](https://github.com/ffuf/ffuf) - Fast web fuzzer to find forgotten files and directories.
- [gobuster](https://github.com/OJ/gobuster) - Directory, file, DNS and virtual host brute forcing.
- [dirsearch](https://github.com/maurosoria/dirsearch) - Web path scanner with ready word lists.
- [nuclei-templates](https://github.com/projectdiscovery/nuclei-templates) - Community templates that detect exposed panels, configs and backups.

## All-in-one scanners

- [Internet.nl](https://internet.nl/) - Tests a website and its email for modern standards: IPv6, DNSSEC, HTTPS, headers, DMARC, STARTTLS.
- [Internet.nl source](https://github.com/internetstandards/Internet.nl) - Self-hostable code of the Internet.nl test.
- [Hardenize](https://www.hardenize.com/) - Public report on a domain's DNS, email and TLS setup.
- [ImmuniWeb SSL Security Test](https://www.immuniweb.com/ssl/) - TLS test with compliance hints.
- [attackscout-cli](https://github.com/AttackScout/attackscout-cli) - Command line audit of a domain's public exposure: headers, TLS, DMARC and deadlines.
- [nuclei](https://github.com/projectdiscovery/nuclei) - Template based scanner for misconfigurations and known issues.
- [httpx](https://github.com/projectdiscovery/httpx) - Probes many hosts at once for status, title, TLS and technology.
- [Nikto](https://github.com/sullo/nikto) - Web server scanner for dangerous files and outdated software.
- [WhatWeb](https://github.com/urbanadventurer/WhatWeb) - Identifies the technologies and versions a site exposes.
- [pshtt](https://github.com/cisagov/pshtt) - CISA scanner for HTTPS and HSTS best practices across many domains.
- [ZAP](https://www.zaproxy.org/) - OWASP's free web application scanner, with a passive baseline mode.
- [urlscan.io](https://urlscan.io/) - Shows what a page loads, from which hosts, and its certificates.
- [Shodan](https://www.shodan.io/) - Search engine for exposed services and banners on Internet hosts.
- [Google Safe Browsing site status](https://transparencyreport.google.com/safe-browsing/search) - Checks whether Google flags a site as unsafe.
- [VirusTotal](https://www.virustotal.com/) - URL and domain reputation across many security vendors.
- [FarSec Website Security Checker](https://farsec.com.pk/security-check.html) - Grades HTTPS, headers, SPF, DKIM and DMARC, and lists registered look-alike domains.

## Continuous checks in CI

- [ZAP Baseline Scan action](https://github.com/zaproxy/action-baseline) - Runs a passive ZAP scan of a deployed URL in GitHub Actions.
- [ZAP Full Scan action](https://github.com/zaproxy/action-full-scan) - Active ZAP scan of a staging URL in GitHub Actions.
- [ZAP API Scan action](https://github.com/zaproxy/action-api-scan) - Scans an API from its OpenAPI, SOAP or GraphQL definition.

## Standards and references

- [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116) - A file format to aid in security vulnerability disclosure (`security.txt`).
- [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489) - Domain-based Message Authentication, Reporting and Conformance (DMARC).
- [RFC 7208](https://www.rfc-editor.org/rfc/rfc7208) - Sender Policy Framework (SPF).
- [RFC 8461](https://www.rfc-editor.org/rfc/rfc8461) - SMTP MTA Strict Transport Security (MTA-STS).
- [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797) - HTTP Strict Transport Security (HSTS).
- [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) - Robots Exclusion Protocol.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - Reference methodology for testing web applications.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) - Verification requirements for web application security.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) - Concise guides on most web security topics.
- [M3AAWG](https://www.m3aawg.org/) - Industry best practices against email abuse.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.

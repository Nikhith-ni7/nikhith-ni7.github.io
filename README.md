# Sai Nikhith Atmakuri · Security Operations

**[Open the live portfolio](https://nikhith-ni7.github.io/)** · [View résumé (PDF)](https://nikhith-ni7.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/sai-nikhith-atmakuri-204b501b1/) · [Email](mailto:satmakuri7@gmail.com)

I’m a Tier 2 SOC analyst at Booz Allen Hamilton. I investigate incidents for federal clients using Microsoft Sentinel and Defender XDR. My work on 30+ KQL rules helped reduce false positives by about 35%. Sentinel playbooks helped cut mean response time by about 30%.

[![Desktop preview of Sai Nikhith Atmakuri’s security operations portfolio](docs/screenshot-desktop.png)](https://nikhith-ni7.github.io/)

[Mobile preview](docs/screenshot-mobile.png) · [Experience](https://nikhith-ni7.github.io/#experience) · [Incident reports](https://nikhith-ni7.github.io/#writeups) · [Skills](https://nikhith-ni7.github.io/#skills) · [Certifications](https://nikhith-ni7.github.io/#credentials)

## Featured security labs

These projects use simulated attacks in lab environments. Each repository documents the tests and their limitations.

| Project | What I tested |
| --- | --- |
| [Detection-as-code pipeline](https://github.com/Nikhith-ni7/detection-as-code-pipeline) | Tested 12 Sigma rules against 67 labeled events before converting them to Splunk SPL and Microsoft KQL. |
| [Sentinel identity detection](https://github.com/Nikhith-ni7/sentinel-identity-detection-lab) | Built seven KQL rules and confirmed that six generated incidents in Sentinel. |
| [AI-assisted alert triage](https://github.com/Nikhith-ni7/ai-assisted-alert-triage) | The rules resolved 19 of 25 difficult cases and routed the other six to an analyst. |
| [Ransomware precursor investigation](https://github.com/Nikhith-ni7/ransomware-precursor-investigation) | Correlated Kerberoasting, certificate abuse and backup deletion in an incident timeline. |

## View the live site

Open **[nikhith-ni7.github.io](https://nikhith-ni7.github.io/)** in your browser. GitHub Pages hosts the portfolio directly. You can also use the website link in the repository’s **About** section.

## Preview changes locally

With Git and Python 3 installed, run the following commands in a terminal.

```sh
git clone https://github.com/Nikhith-ni7/nikhith-ni7.github.io.git
cd nikhith-ni7.github.io
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/). Save edits and refresh the page to see them. Press **Ctrl+C** in the terminal to stop the server.

The site uses plain HTML, CSS and JavaScript. There’s no package installation or build step. Inter and JetBrains Mono load from Google Fonts.

## Publish with GitHub Pages

The [Pages workflow](.github/workflows/pages.yml) checks the public files and deploys them automatically on pushes to `main`.

1. Edit [index.html](index.html) for content, styling or interactions. Replace [resume.pdf](resume.pdf) or [images/profile.jpg](images/profile.jpg) at the same path when updating those files.
2. Preview the changes on desktop and mobile. Check the navigation, project links and résumé.
3. Commit the changes and push to `main`, or merge a pull request into `main`. GitHub Pages deploys automatically.
4. Check the [Pages deployment in Actions](https://github.com/Nikhith-ni7/nikhith-ni7.github.io/actions) and open the [live site](https://nikhith-ni7.github.io/) after it succeeds.

If publishing stops, open **Settings → Pages → Build and deployment**. Confirm that **GitHub Actions** is selected. To retry, open [Publish portfolio](https://github.com/Nikhith-ni7/nikhith-ni7.github.io/actions/workflows/pages.yml) and choose **Run workflow** on `main`. The [old-site branch](https://github.com/Nikhith-ni7/nikhith-ni7.github.io/tree/old-site) is an archive.

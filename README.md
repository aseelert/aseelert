### Hi, I'm Alexander 👋

I build tools and demos for people who work with data and customers: **Bublex** for account notes, plus streaming and
lakehouse demos with Confluent, Kafka, Flink and IBM watsonx.data.

---

<h2><img src="https://raw.githubusercontent.com/aseelert/bublex/main/docs/assets/logo.png" width="44" height="44" alt="" align="absmiddle">&nbsp;Bublex: where notes become answers</h2>

**Local-first notes for people who look after customer accounts.** Write down what happened in a meeting, tie the note to the
account, the people and the open deals, and keep track of what still has to be done. A language model on your own computer
(Ollama) summarises notes, drafts activities and answers questions. Nothing leaves your machine unless you choose to.

<a href="https://aseelert.github.io/bublex/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aseelert/bublex/main/docs/assets/screenshots/home-dark.png">
    <img alt="Bublex home: today at a glance, quick capture and the accounts as bubbles" src="https://raw.githubusercontent.com/aseelert/bublex/main/docs/assets/screenshots/home.png">
  </picture>
</a>


**[Documentation](https://aseelert.github.io/bublex/)** · [Quickstart](https://aseelert.github.io/bublex/getting-started/quickstart/) · [Repository](https://github.com/aseelert/bublex) · Apache 2.0

---

### Mac

<a href="https://github.com/aseelert/ibmas-bublex-wall"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aseelert/ibmas-bublex-wall/main/docs/images/menu-panel-dark.png"><img src="https://raw.githubusercontent.com/aseelert/ibmas-bublex-wall/main/docs/images/menu-panel.png" width="300" alt="Bublex Wall in the menu bar: three walls, two open, one signing in" align="right"></picture></a>

<img src="https://raw.githubusercontent.com/aseelert/ibmas-bublex-wall/main/docs/images/logo.png" width="28" height="28" alt="" align="absmiddle">&nbsp;[**Bublex Wall**](https://github.com/aseelert/ibmas-bublex-wall) is a menu bar app for firewalls that only let you through after a sign-in on a web page. It signs in to any number of these portals, checks every minute that they are still open, and signs in again after sleep, a network change or a VPN reconnect. Passwords stay in the macOS Keychain.

[Documentation](https://aseelert.github.io/ibmas-bublex-wall/) · [Download](https://github.com/aseelert/ibmas-bublex-wall/releases/latest) · [Repository](https://github.com/aseelert/ibmas-bublex-wall) · Swift and SwiftUI, Apple Silicon, macOS 14 or later

<br clear="right">

### Streaming

Confluent Platform with change data capture and Flink SQL, on OpenShift or on a laptop, fed by an insurance data generator.

| Project | What it is | Docs |
|---|---|---|
| <img src="https://raw.githubusercontent.com/aseelert/ibmas-confluent-openshift/main/docs/assets/logo.svg" width="28" height="28" alt="" align="absmiddle">&nbsp;[**Streaming via OpenShift**](https://github.com/aseelert/ibmas-confluent-openshift) | Confluent Platform 8.4 (KRaft) with Confluent for Kubernetes, Debezium CDC from PostgreSQL, Flink SQL with CMF, Control Center | [docs](https://aseelert.github.io/ibmas-confluent-openshift/) |
| <img src="https://raw.githubusercontent.com/aseelert/ibmas-confluent-docker-all-in-one/main/docs/assets/logo.svg" width="28" height="28" alt="" align="absmiddle">&nbsp;[**Streaming Local**](https://github.com/aseelert/ibmas-confluent-docker-all-in-one) | The same on your laptop with Docker Compose, based on cp-all-in-one; optional Oracle | [docs](https://aseelert.github.io/ibmas-confluent-docker-all-in-one/) |
| <img src="https://raw.githubusercontent.com/aseelert/ibmas-datagen-insurance/main/docs/assets/logo.svg" width="28" height="28" alt="" align="absmiddle">&nbsp;[**Insurance Bublex**](https://github.com/aseelert/ibmas-datagen-insurance) | Insurance test data with planted defects for Kafka, PostgreSQL and Oracle, with live pipeline validation. Image [`aseelert/insurance-data-generator`](https://hub.docker.com/r/aseelert/insurance-data-generator) | [docs](https://aseelert.github.io/ibmas-datagen-insurance/) |

### watsonx.data

| Project | What it is |
|---|---|
| [**ibmas-watsonxdata-dbt**](https://github.com/aseelert/ibmas-watsonxdata-dbt) | Lakehouse demo: dbt into Apache Iceberg on watsonx.data, then Metabase, Spark, Kafka and Flink, Airflow, OpenLineage and OpenMetadata |
| [ibmas-watsonxdata](https://github.com/aseelert/ibmas-watsonxdata) | Install watsonx.data standalone on a Red Hat OpenShift single node cluster |
| [ibmas-enable-masking-wxd-ikc](https://github.com/aseelert/ibmas-enable-masking-wxd-ikc) | Column masking in watsonx.data with IBM Knowledge Catalog data protection rules |

#### Contribution stats

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=aseelert&show_icons=true&hide_border=true&theme=github_dark&title_color=8b7bff&icon_color=8b7bff">
    <img height="170" alt="GitHub stats of aseelert" src="https://github-readme-stats.vercel.app/api?username=aseelert&show_icons=true&hide_border=true&title_color=6047ff&icon_color=6047ff">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=aseelert&layout=compact&langs_count=8&hide_border=true&theme=github_dark&title_color=8b7bff">
    <img height="170" alt="Most used languages of aseelert" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aseelert&layout=compact&langs_count=8&hide_border=true&title_color=6047ff">
  </picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=aseelert&theme=dark&hide_border=true&ring=8b7bff&fire=8b7bff&currStreakLabel=8b7bff">
  <img alt="GitHub streak of aseelert" src="https://streak-stats.demolab.com?user=aseelert&hide_border=true&ring=6047ff&fire=6047ff&currStreakLabel=6047ff">
</picture>

![Profile views](https://komarev.com/ghpvc/?username=aseelert&color=6047ff&style=flat-square)

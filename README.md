<div align="center">
    <p align="center">
        <a href="https://sigmahq.io/">
          <img width="25%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/SIGMA_Logo.png" />
        </a>
    </p>

```mermaid
flowchart TD
    A["Security<br/>Telemetry"]

    B["Windows<br/>Event Logs"]
    C["Linux<br/>Audit Logs"]
    D["Cloud<br/>Audit Logs"]

    A --> B
    A --> C
    A --> D

    E["Sigma<br/>YAML<br/>Rule"]

    F["pySigma<br/>Processing<br/>Pipeline"]
    G["SIEM Backend Conversion"]

    E --> F --> G

    G --> H["Splunk<br/>SPL"]
    G --> I["Microsoft<br/>Sentinel<br/>KQL"]
    G --> J["Elastic Query"]

    B --> K["Security<br/>Analytics<br/>Platform"]
    C --> K
    D --> K

    H --> K
    I --> K
    J --> K

    K --> L["Detection<br/>Matches"]
    L --> M["Alert<br/>Investigation"]

    classDef input fill:#E3F2FD,color:#0D47A1,stroke:#1976D2,stroke-width:2px
    classDef processing fill:#FFF3E0,color:#E65100,stroke:#FB8C00,stroke-width:2px
    classDef output fill:#E8F5E9,color:#1B5E20,stroke:#43A047,stroke-width:2px

    class A,B,C,D input
    class E,F,G,H,I,J,K processing
    class L,M output
```

# **`Awesome`** [SIGMA](https://github.com/SigmaHQ/sigma) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PLBsZM1Kd3b98&si=c-hqqiSxH_W1gQxq)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)]()

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
timeline
    title Sigma Detection Rules - History and Evolution

    2016 : Sigma Project Founded
         : Florian Roth and Thomas Patzke
         : First public GitHub commit
         : Generic log detection format

    2017 : Initial Sigma Ecosystem
         : YAML-based detection rules
         : Splunk and Elasticsearch backends
         : Additional SIEM integrations
         : MITRE ATT&CK tagging

    2018 : Community Adoption
         : Growing detection rule repository
         : Security operations integration
         : Threat hunting applications

    2019 : Detection Engineering Expansion
         : More community detection rules
         : Improved metadata and tagging
         : Expanded SIEM conversion support

    2020 : Cross-Platform Detection
         : Windows and Linux telemetry
         : Cloud log detection
         : MITRE ATT&CK mapping improvements

    2021 : Sigma Specification Refinements
         : Rule status improvements
         : Detection logic clarifications
         : Community rule validation

    2022 : pySigma Development
         : New Python conversion framework
         : Modular backend architecture
         : Processing pipelines
         : Correlation specification development

    2023 : Modern Sigma Tooling
         : pySigma ecosystem expansion
         : sigma-cli
         : Improved detection portability
         : SIEM-specific processing pipelines

    2024 : Sigma Specification V2
         : Modernized rule specification
         : Sigma Filters
         : Correlation rules
         : Legacy sigmac retired

    2025 : Sigma Specification 2.1
         : Updated rule specification
         : Correlation specification 2.1
         : Advanced event relationships
         : Improved standardization

    2026 : Modern Sigma Ecosystem
         : Continued SigmaHQ rule releases
         : pySigma 2.x development
         : Detection engineering automation
         : Cross-platform threat detection
```

## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-sigma/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-sigma-)

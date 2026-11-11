# Welcome to the OpenET Initiative

OpenET addresses a long-standing fragmentation problem in the eye-tracking ecosystem, where researchers and developers must navigate a complex landscape of device-specific SDKs, programming languages, and incompatible data formats. Currently, integrating multiple eye trackers into a single experimental or analytical pipeline requires substantial custom engineering effort, often resulting in duplicated work and reduced reproducibility.

Read the paper: [Saxena, S., Fink, L. (2026). OpenET: Converging on Open Standards for Hardware-Interfacing and Data-Sharing in Eye-Tracking. *Communications in Computer and Information Science, Springer Nature*. https://doi.org/10.1007/978-3-032-30819-1_62](https://doi.org/10.1007/978-3-032-30819-1_62)

## Motivation

![fragmentation-problem](assets/frag1-v2.jpg)

We’re not the first to attempt this—many great community contributions have already worked to tackle fragmentation in eye tracking. Researchers and developers have built [Lab Streaming Layer](https://github.com/mit-ll/Signal-Acquisition-Modules-for-Lab-Streaming-Layer) adapters for different eye trackers, created [Eye-tracking-BIDS](https://github.com/bids-standard/eye2bids) adapters for systems like EyeLink, and developed plugins to connect devices with experiment builders such as PsychoPy and jsPsych. However, these efforts are tied to specific hardware, software, and/or experimental setups. The goal of OpenET is to bring these contributions together and converge like-minded people and thought leaders towards developing an interoperable standard that works across eye-tracking devices and procedures.


## How do we aim to solve the fragmentation problem?

![fragmentation-problem](assets/frag2-v2.jpg)

OpenET introduces a unified approach built on three core components: a shared data schema, and a set of interoperable REST and asynchronous APIs. The schema defines a common structure for representing eye-tracking data—such as gaze vectors, pupil metrics, timestamps, and calibration metadata—ensuring consistency across devices. On top of this schema, REST APIs enable on-demand access to eye-tracking data, while asynchronous APIs support real-time streaming for interactive and time-sensitive applications.

## Developers' statement

The proposed standard builds on a strong foundation of existing open standards that make OpenET possible. We gratefully acknowledge the communities behind [OpenAPI](https://www.openapis.org/), [AsyncAPI](https://www.asyncapi.com/en), and [JSON Schema](https://json-schema.org/community), whose descriptive frameworks underpin this work.

Just how it helps openET to benefit from these interdisciplinary contributions, we also recognise the difficulty it brings to a new user/reader in parsing everything here. We strive to keep OpenET as accessible as possible and actively welcome contributions through our open governance model. If something feels unfamiliar or difficult, we encourage you to see it as an opportunity to learn and engage with others—and to help others in return. Ultimately, our goal is to make sure that the initiative is community-driven and leaves no one behind. 




## Get involved

👥 Participate in the OpenET [Working Group](https://forms.office.com/r/xJBF1P5d3p)

💬 Join [discussions](https://github.com/orgs/OpenET-Initiative/discussions) and share feedback

🛠️ Propose changes or improvements to the [specs](https://github.com/OpenET-Initiative/openet-spec/tree/main/docs/spec)



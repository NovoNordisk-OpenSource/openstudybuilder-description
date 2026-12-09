# Introduction to OpenStudyBuilder

## Release of OpenStudyBuilder

OpenStudyBuilder - the open-source metadata and study definition repository for digital study design specifications and standards management - was first released on 24 October 2022 and has been growing in functionality and community ever since. The complete solution is freely available on [GitHub](https://github.com/NovoNordisk-OpenSource/openstudybuilder-solution){target=_blank}! You can check out this metadata and study definition repository locally, install it on a server or cloud or you can request access to the public available [sandbox](guide_sandbox.md) to play around with example data even without installing anything!  

Thanks to Novo for sharing this as open source to enable the next level of collaboration! Since May 2026, OpenStudyBuilder is developed further in a formal [collaboration](collab_intro.md) between Novo, Bayer and Boehringer Ingelheim - and it stays open source and free for everyone.

## What is the OpenStudyBuilder?

OpenStudyBuilder is the open-source solution for the industry, establishing a single, standardized source of truth for digital study design specifications - and unlocking data- and AI-driven operational and scientific excellence across clinical development. As a metadata and study definition repository, it enables efficient and consistent management of studies and standards, from protocol development all the way to study reporting.

The solution is built on graph technology, which supports FAIR data, traceability and automation. As an implementation of the Digital Data Flow (DDF) supporting the CDISC USDM representation, it drives the end-to-end flow of study information. Because study definitions and standards are managed in one place, they can be reused for protocol generation, CRF design, EDC setup and other downstream processes. Automation and interoperability are at the core, enabled by a powerful API that provides the complete functionality through a standard interface.

![What is OpenStudyBuilder Description](./img/guide_intro_00.png)

### The Library

The library is available to manage all kinds of standards. This starts from controlled terminology, through dictionaries like SNOMED, LOINC, UCUM and others, data models like the implementation guides for SDTM and ADAM, but also the sponsor specific data models and also protocol standards. All updates are version controlled and tracable.

### The Study Area

All study-related content which is needed for the protocol and downstream automations, like the SDTM Trial Domains and annotated Case Report Forms or EDC Setup information, can be managed in the study area. Objectives, endpoints, study design, population and much more. Complex studies can be split into sub-studies to be able to manage also complex study designs. A core element of the study setup is the Schedule of Activities which can be reused to automate many downstream processes. Furhtermore, studies can be exported in the CDISC USDM format and visualized as ICH M11 protocol content.  

### The API

The API is the backbone of OpenStudyBuilder. The application itself reads and writes all data exclusively through the API - so everything you can do in the user interface can also be done programmatically. The API enforces the business logic, versioning and access control, ensuring that data stays consistent no matter which tool is used. The API follows the OpenAPI standard and comes with interactive Swagger documentation to explore and try out the endpoints - see the [API guide](guide_api.md) for details.

![OpenStudyBuilder Tool Screenshot Collection](./img/guide_intro_01.png)

### The Documentation

Information about OpenStudyBuilder is available from several sources, depending on what you are looking for:

- **Project homepage** (this website) - core information about the project, the [collaboration](collab_intro.md), as well as upcoming [events](info_events.md).
- **Tool documentation** - the [solution documentation](https://sandbox.openstudybuilder.com/doc/){target=_blank} comes along with the application itself. It contains user guides, information about the achitecture, dashboards and articles explaining the functionalities in detail.
- **GitHub repository** - the source code and readme files with instructions on how to install all components together or single components, see [GitHub](https://github.com/NovoNordisk-OpenSource/openstudybuilder-solution){target=_blank}.
- **API documentation** - the interactive Swagger documentation of all endpoints, see the [API guide](guide_api.md).

Still having questions? Check the [FAQ](faq.md) or reach out to the community in Slack.

## Demonstration Video

The following video shows a quick demonstration (11 minutes) in Version 0.18 (07-2025).

<iframe
  title="OpenStudyBuilder - Demonstration of Application"
  width=720
  height=405
  src="https://www.youtube.com/embed/7mVddXicmmw"
  frameBorder="0"
  allow="accelerometer; encrypted-media; gyroscope; picture-in-picture"
  allowFullScreen
></iframe>

A more detailed demonstration (80 minutes) from a webinar in 11-2026 is available.

<iframe
  title="OpenStudyBuilder in Action – From Study Design to Downstream Automation"
  width=720
  height=405
  src="https://www.youtube.com/embed/zcmb2MgOYSc"
  frameBorder="0"
  allow="accelerometer; encrypted-media; gyroscope; picture-in-picture"
  allowFullScreen
></iframe>

## Background and Scope

The following video describes the background and scope (from 2023).

<iframe
  title="OpenStudyBuilder - Background & Scope"
  width=720
  height=405
  src="https://www.youtube.com/embed/dagWWR3ZBao"
  frameBorder="0"
  allow="accelerometer; encrypted-media; gyroscope; picture-in-picture"
  allowFullScreen
></iframe>

The OpenStudyBuilder as an outcome of the CDISC 360 project and related to the TransCelerate Digital Data Flow Project is meant to be the core component for all study related activities and tools, managing and providing standards and study metadata. The solution comes along with tools, scripts and a graph database for industry and sponsor standards as well as study definitions. It is not meant to be an Electronic Data Capture (EDC) System, nor a Statistical Computing Environment (SCE) and it is also not planned to contain the clinical data itself. Nevertheless all the metadata is meant to be connected to those systems to enable end-to-end automation.

OpenStudyBuilder is an ongoing project with growing functionality. We align with emerging industry standards like USDM, the biomedical concepts and are activly engaged in industry initialitves like for the CDISC 360i and TransCelerate DigitialDataFlow project. As OpenStudyBuilder is used in production, additional operational data is managed along and some decisions were made before standards provided solutions - for this additional alignment is needed.

Open-source is a key element and we are happy to be part of the CDISC Open Source Alliance (COSA). 

## DDF Context

The OpenStudyBuilder can be seen as a Digital Data Flow (DDF) implementation on top of many other features. For this, any tools supporting DDF will also be able to work with the OpenStudyBuilder especially when using the new USDM exchange standard. Additional information on how the OpenStudyBuilder can be seen in the DDF context is available [online](info_ddf.md).

## Collaboration

The main goal for the OpenStudyBuilder as an open-source project is to allow for next level collaboration. Let's not only share ideas and discuss processes, but share concepts and tools as well!

This vision is now backed by a formal collaboration agreement between Novo, Bayer and Boehringer Ingelheim. A [tiering model](collab_tiers.md) describes how further organizations can join - as contributor, consumer or promoter. The collaboration does not change the open-source nature: everyone can still use the software, build [extensions](guide_extensions.md), develop integrations and [contribute](info_contribution.md) code via the Contributor License Agreement. Learn more in the [collaboration introduction](collab_intro.md) and the [webinar recording](collab_video.md).

Please follow our newsletter in [LinkedIn](https://www.linkedin.com/newsletters/openstudybuilder-6990328054849916928/){target=_blank}, join us in [Slack](https://join.slack.com/t/openstudybuilder/shared_invite/zt-19mtauzic-Jvrhtmy7hGstgyiIvB1Wsw){target=_blank}, write a message to the OpenStudyBuilder team via mail <a href="mailto:OpenStudyBuilder@gmail.com">OpenStudyBuilder@gmail.com</a> or get in touch with us on conferences and similar! You can use the opportunity to get access to the Sandbox environment via mail: <a href="mailto:openstudybuilder@htp42.com?subject=Request%20Sandbox%20Access">openstudybuilder@htp42.com</a> - Request Sandbox Access (see [Sandbox](guide_sandbox.md)). 

## Status and Team

The OpenStudyBuilder is continuously enhanced with new features and fixes to support all end-to-end processes along the road. With Bayer and Boehringer Ingelheim joining as collaboration partners, development is now a joint effort with a shared roadmap. It could become a game changer with a growing community where we as an industry can create and maintain an open tool landscape driven by standards. So please join us. 

It's been a pleasure to work with the OpenStudyBuilder team. Thanks to all working on the OpenStudyBuilder in the past, currently and who will be in the future.  

![OpenStudyBuilder Team at the Novo Meetup](./img/collab_intro_03.png){: .imageNoBorder}
{: class="imageParagraph"}

OpenStudyBuilder Team at the Novo Meetup
{: class="imageDescription"}
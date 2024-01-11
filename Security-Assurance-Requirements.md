11 January 2024

Security Assurance Requirements (SARs) define the approach for evaluating a product against the SFRs in a Protection Profile.  


```xml
    <section id="sar" title="Security Assurance Requirements"> 
      The Security Functional Requirements (SFRs) in <xref to="sfr"/> are a formal
      instantiation of the Security Objectives. The PP identifies the Security Assurance
      Requirements (SARs) to frame the extent to which the evaluator assesses the documentation
      applicable for the evaluation and performs independent testing.<htm:br/><htm:br/> This section
      lists the set of SARs from CC part 3 that are required in evaluations against this PP.
      Individual Evaluation Activities to be performed are specified both in <xref to="sfr"/>
      as well as in this section. <htm:br/><htm:br/> The general model for evaluation of TOEs
      against STs written to conform to this PP is as follows:<htm:br/><htm:br/> After the ST has
      been approved for evaluation, the ITSEF will obtain the
      TOE, supporting environmental IT, and the administrative/user guides for the TOE. The ITSEF is
      expected to perform actions mandated by the Common Evaluation Methodology (CEM) for the ASE
      and ALC SARs. The ITSEF also performs the Evaluation Activities contained within <xref
        to="sfr"/>, which are intended to be an interpretation of the other CEM evaluation
      requirements as they apply to the specific technology instantiated in the TOE. The Evaluation
      Activities that are captured in <xref to="sfr"/> also provide clarification as to what
      the developer needs to provide to demonstrate the TOE is compliant with the PP.
      <htm:br/><htm:br/> 
      The TOE Security Assurance Requirements are identified in <xref to="sartable"/>.<htm:br/><htm:br/> 
      <ctr id="sartable" ctr-type="Table">: Security Assurance Requirements</ctr>
      <htm:table>
        <htm:tr class="header">
          <htm:td>Assurance Class</htm:td><htm:td>Assurance Components</htm:td>
        </htm:tr>
        <htm:tr>
          <htm:td rowspan="7">Security Target (ASE)</htm:td>
          <htm:td>Conformance Claims (ASE_CCL.1)</htm:td>
        </htm:tr>
        <htm:tr><htm:td>Extended Components Definition (ASE_ECD.1)</htm:td></htm:tr>
        <htm:tr><htm:td>ST Introduction (ASE_INT.1)</htm:td></htm:tr>
        <htm:tr><htm:td>Security Objectives for the Operational Environment
          (ASE_OBJ.1)</htm:td></htm:tr>
        <htm:tr><htm:td>Stated Security Requirements (ASE_REQ.1)</htm:td></htm:tr>
        <htm:tr><htm:td>Security Problem Definition (ASE_SPD.1)</htm:td></htm:tr>
        <htm:tr><htm:td>TOE Summary Specification (ASE_TSS.1)</htm:td></htm:tr>
        <htm:tr>
          <htm:td>Development (ADV)</htm:td>
          <htm:td>Basic Functional Specification (ADV_FSP.1)</htm:td>
        </htm:tr>
        <htm:tr>
          <htm:td rowspan="2">Guidance Documents (AGD)</htm:td>
          <htm:td>Operational User Guidance (AGD_OPE.1)</htm:td>
        </htm:tr>
        <htm:tr><htm:td>Preparative Procedures (AGD_PRE.1)</htm:td></htm:tr>
        <htm:tr>
          <htm:td rowspan="3">Life Cycle Support (ALC)</htm:td>
          <htm:td>Labeling of the TOE (ALC_CMC.1)</htm:td>
        </htm:tr>
        <htm:tr><htm:td>TOE CM Coverage (ALC_CMS.1)</htm:td></htm:tr>
        <htm:tr><htm:td>Timely Security Updates (ALC_TSU_EXT)</htm:td></htm:tr>
        <htm:tr>
          <htm:td>Tests (ATE)</htm:td>
          <htm:td>Independent Testing – Sample (ATE_IND.1)</htm:td>
        </htm:tr>
        <htm:tr>
          <htm:td>Vulnerability Assessment (AVA)</htm:td>
          <htm:td>Vulnerability Survey (AVA_VAN.1)</htm:td>
        </htm:tr>
      </htm:table>
      <section id="ase" title="Class ASE: Security Target"> The ST is evaluated as per ASE
        activities defined in the CEM for ASE_CCL.1, ASE_ECD.1, ASE_INT.1, ASE_OBJ.2, ASE_REQ.2,
        ASE_SPD.1, and ASE_TSS.1. In addition, there may be Evaluation Activities specified within
          <xref to="sfr"/> that call for necessary descriptions to be included in the TSS
        that are specific to the TOE technology type.</section>
      <section id="adv" title="Class ADV: Development"> The design information about the TOE is
        contained in the guidance documentation available to the end user as well as the TSS portion
        of the ST, and any additional information required by this PP that is not to be made public.
          <a-component cc-id="adv_fsp.1" name="Basic Functional Specification">
          <summary>The functional specification describes the TOE Security Functions Interface
              (TSFIs). It is not necessary to have a formal or
            complete specification of these interfaces. Additionally, because TOEs conforming to
            this PP will necessarily have interfaces to the Operational Environment that are not
            directly invokable by TOE users, there is little point specifying that such interfaces
            be described in and of themselves since only indirect testing of such interfaces may be
            possible. For this PP, the activities for this family should focus on understanding the
            interfaces presented in the TSS in response to the functional requirements and the
            interfaces presented in the AGD documentation. No additional "functional specification"
            documentation is necessary to satisfy the evaluation activities specified.
            <htm:br/><htm:br/> The interfaces that need to be evaluated are characterized through
            the information needed to perform the evaluation activities listed, rather than as an
            independent, abstract list.</summary>
          <a-element type="D">
            <title>The developer shall provide a functional specification.</title>
          </a-element>
          <a-element type="D">
            <title>The developer shall provide a tracing from the functional specification to the
              SFRs.</title>
            <note role="application">As indicated in the introduction to this section, the
              functional specification is comprised of the information contained in the AGD_OPE,
              AGD_PRE, and the API information that is provided to application developers, including
              the APIs that require privilege to invoke. <htm:br/><htm:br/> The developer may
              reference a website accessible to application developers and the evaluator. The API
              documentation must include those interfaces required in this profile. The API
              documentation must clearly indicate to which products and versions each available
              function applies. <htm:br/><htm:br/> The evaluation activities in the functional
              requirements point to evidence that should exist in the documentation and TSS section;
              since these are directly associated with the SFRs, the tracing in element ADV_FSP.1.2D
              is implicitly already done and no additional documentation is necessary.</note>
          </a-element>
          <a-element type="C">
            <title>The functional specification shall describe the purpose and method of use for
              each SFR-enforcing and SFR-supporting TSFI.</title>
          </a-element>
          <a-element type="C">
            <title>The functional specification shall identify all parameters associated with each
              SFR-enforcing and SFR-supporting TSFI.</title>
          </a-element>
          <a-element type="C">
            <title>The functional specification shall provide rationale for the implicit
              categorization of interfaces as SFR-non-interfering.</title>
          </a-element>
          <a-element type="C">
            <title>The tracing shall demonstrate that the SFRs trace to 
                TSFIs in the functional specification.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets all requirements
              for content and presentation of evidence.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall determine that the functional specification is an accurate
              and complete instantiation of the SFRs.</title>
            <aactivity>There are no specific evaluation activities associated with these SARs, except
              ensuring the information is provided. The functional specification documentation is
              provided to support the evaluation activities described in <xref to="sfr"/>,
              and other activities described for AGD, ATE, and AVA SARs. The requirements on the
              content of the functional specification information is implicitly assessed by virtue
              of the other evaluation activities being performed; if the evaluator is unable to
              perform an activity because there is insufficient interface information, then an
              adequate functional specification has not been provided. </aactivity>
          </a-element>
        </a-component>
      </section>
      <section id="agd" title="Class AGD: Guidance Documentation"> The guidance documents will be
        provided with the ST. Guidance must include a description of how the IT personnel verifies
        that the Operational Environment can fulfill its role for the security functionality. The
        documentation should be in an informal style and readable by the IT personnel.
        <htm:br/><htm:br/> Guidance must be provided for every operational environment that the
        product supports as claimed in the ST. This guidance includes: <htm:ul>
          <htm:li>instructions to successfully install the TSF in that environment</htm:li>
          <htm:li>instructions to manage the security of the TSF as a product and as a component of
            the larger operational environment</htm:li>
          <htm:li>instructions to provide a protected administrative capability</htm:li>
        </htm:ul>
        <htm:br/> Guidance pertaining to particular security functionality is also provided;
        requirements on such guidance are contained in the evaluation activities specified with each
        requirement. <a-component cc-id="agd_ope.1" name="Operational User Guidance">
          <a-element type="D">
            <title>The developer shall provide operational user guidance.</title>
            <note role="application">The operational user guidance does not have to be contained in
              a single document. Guidance to users, administrators and application developers can be
              spread among documents or web pages. Where appropriate, the guidance documentation is
              expressed in the eXtensible Configuration Checklist Description Format (XCCDF) to
              support security automation.<htm:br/><htm:br/> Rather than repeat information here,
              the developer should review the evaluation activities for this component to ascertain
              the specifics of the guidance that the evaluator will be checking for. This will
              provide the necessary information for the preparation of acceptable guidance.</note>
          </a-element>
          <a-element type="C">
            <title>The operational user guidance shall describe, for each user role, the
              user-accessible functions and privileges that should be controlled in a secure
              processing environment, including appropriate warnings.</title>
            <note role="application">User and administrator (e.g., MDM agent), and application
              developer are to be considered in the definition of user role.</note>
          </a-element>
          <a-element type="C">
            <title>The operational user guidance shall describe, for each user role, how to use the
              available interfaces provided by the TOE in a secure manner.</title>
          </a-element>
          <a-element type="C">
            <title>The operational user guidance shall describe, for each user role, the available
              functions and interfaces, in particular all security parameters under the control of
              the user, indicating secure values as appropriate.</title>
          </a-element>
          <a-element type="C">
            <title>The operational user guidance shall, for each user role, clearly present each
              type of security-relevant event relative to the user-accessible functions that need to
              be performed, including changing the security characteristics of entities under the
              control of the TSF.</title>
          </a-element>
          <a-element type="C">
            <title>The operational user guidance shall identify all possible modes of operation of
              the OS (including operation following failure or operational error), their
              consequences, and implications for maintaining secure operation.</title>
          </a-element>
          <a-element type="C">
            <title>The operational user guidance shall, for each user role, describe the security
              measures to be followed in order to fulfill the security objectives for the
              operational environment as described in the ST.</title>
          </a-element>
          <a-element type="C">
            <title>The operational user guidance shall be clear and reasonable.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets all requirements
              for content and presentation of evidence. </title>
            <aactivity>Some of the contents of the operational guidance are verified by the
              evaluation activities in <xref to="sfr"/> and evaluation of the TOE according to
              the <xref to="CEM"/>. The following additional information is also required.
              <htm:br/><htm:br/> The operational guidance shall contain a list of natively installed
              applications and any relevant version numbers. If any third party vendors are
              permitted to install applications before purchase by the end user or enterprise, these
              applications shall also be listed.<htm:br/><htm:br/> The operational guidance shall
              contain instructions for configuring the cryptographic engine associated with the
              evaluated configuration of the TOE. It shall provide a warning to the administrator
              that use of other cryptographic engines was not evaluated nor tested during the CC
              evaluation of the TOE. <htm:br/><htm:br/> The documentation must describe the process
              for verifying updates to the TOE by verifying a digital signature. The evaluator shall
              verify that this process includes the following steps: <htm:ul>
                <htm:li>Instructions for obtaining the update itself. This should include
                  instructions for making the update accessible to the TOE (e.g., placement in a
                  specific directory).</htm:li>
                <htm:li>Instructions for initiating the update process, as well as discerning
                  whether the process was successful or unsuccessful. This includes generation of
                  the hash/digital signature.</htm:li>
              </htm:ul> The TOE will likely contain security functionality that does not fall in the
              scope of evaluation under this PP. The operational guidance shall make it clear to an
              administrator which security functionality is covered by the evaluation activities.
            </aactivity>
          </a-element>
        </a-component>
        <a-component cc-id="agd_pre.1" name="Preparative Procedures">
          <a-element type="D">
            <title>The developer shall provide the TOE, including its preparative
              procedures.</title>
            <note role="application">As with the operational guidance, the developer should look to
              the evaluation activities to determine the required content with respect to preparative
              procedures.</note>
          </a-element>
          <a-element type="C">
            <title>The preparative procedures shall describe all the steps necessary for secure
              acceptance of the delivered TOE in accordance with the developer's delivery
              procedures.</title>
          </a-element>
          <a-element type="C">
            <title>The preparative procedures shall describe all the steps necessary for secure
              installation of the TOE and for the secure preparation of the operational environment
              in accordance with the security objectives for the operational environment as
              described in the ST.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets all requirements
              for content and presentation of evidence.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall apply the preparative procedures to confirm that the OS can
              be prepared securely for operation.</title>
            <aactivity>As indicated in the introduction above, there are significant expectations
              with respect to the documentation—especially when configuring the operational
              environment to support TOE functional requirements. The evaluator shall check to
              ensure that the guidance provided for the TOE adequately addresses all platforms
              claimed for the TOE in the ST. </aactivity>
          </a-element>
        </a-component>
      </section>
      <section id="alc" title="Class ALC: Life-cycle Support"> At the assurance level provided
        for TOEs conformant to this PP, life-cycle support is limited to end-user-visible aspects of
        the life-cycle, rather than an examination of the TOE vendor’s development and configuration
        management process. This is not meant to diminish the critical role that a developer’s
        practices play in contributing to the overall trustworthiness of a product; rather, it is a
        reflection on the information to be made available for evaluation at this assurance level.
          <a-component cc-id="alc_cmc.1" name="Labeling of the TOE">
          <summary>This component is targeted at identifying the TOE such that it can be
            distinguished from other products or versions from the same vendor and can be easily
            specified when being procured by an end user. </summary>
          <a-element type="D">
            <title>The developer shall provide the TOE and a reference for the TOE.</title>
          </a-element>
          <a-element type="C">
            <title>The TOE shall be labeled with a unique reference.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets all requirements
              for content and presentation of evidence.</title>
            <aactivity>The evaluator shall check the ST to ensure that it contains an identifier
              (such as a product name/version number) that specifically identifies the version that
              meets the requirements of the ST. Further, the evaluator shall check the AGD guidance
              and TOE samples received for testing to ensure that the version number is consistent
              with that in the ST. If the vendor maintains a web site advertising the TOE, the
              evaluator shall examine the information on the web site to ensure that the information
              in the ST is sufficient to distinguish the product.</aactivity>
          </a-element>
        </a-component>
        <a-component cc-id="alc_cms.1" name="TOE CM Coverage">
          <summary>Given the scope of the TOE and its associated evaluation evidence requirements,
            this component’s evaluation activities are covered by the evaluation activities listed for
            ALC_CMC.1.</summary>
          <a-element type="D">
            <title> The developer shall provide a configuration list for the TOE. </title>
          </a-element>
          <a-element type="C">
            <title>The configuration list shall include the following: the TOE itself; and the
              evaluation evidence required by the SARs.</title>
          </a-element>
          <a-element type="C">
            <title>The configuration list shall uniquely identify the configuration items.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets all requirements
              for content and presentation of evidence.</title>
            <note role="Application"> The "evaluation evidence required by the SARs" in this PP is
              limited to the information in the ST coupled with the guidance provided to
              administrators and users under the AGD requirements. By ensuring that the TOE is
              specifically identified and that this identification is consistent in the ST and in
              the AGD guidance (as done in the evaluation activity for ALC_CMC.1), the evaluator
              implicitly confirms the information required by this component.<htm:br/><htm:br/>
              Life-cycle support is targeted aspects of the developer’s life-cycle and instructions
              to providers of applications for the developer’s devices, rather than an in-depth
              examination of the TSF manufacturer’s development and configuration management
              process. This is not meant to diminish the critical role that a developer’s practices
              play in contributing to the overall trustworthiness of a product; rather, it’s a
              reflection on the information to be made available for evaluation.</note>
            <aactivity> The evaluator shall ensure that the developer has identified (in
              public-facing development guidance for their platform) one or more development
              environments appropriate for use in developing applications for the developer’s
              platform. For each of these development environments, the developer shall provide
              information on how to configure the environment to ensure that buffer overflow
              protection mechanisms in the environment(s) are invoked (e.g., compiler and linker
              flags). The evaluator shall ensure that this documentation also includes an indication
              of whether such protections are on by default, or have to be specifically enabled.
              <htm:br/><htm:br/> The evaluator shall ensure that the TSF is uniquely identified
              (with respect to other products from the TSF vendor), and that documentation provided
              by the developer in association with the requirements in the ST is associated with the
              TSF using this unique identification.</aactivity>
          </a-element>
        </a-component>
        <a-component cc-id="alc_tsu_ext.1" name="Timely Security Updates">
          <summary>This component requires the TOE developer, in conjunction with any other
            necessary parties, to provide information as to how the end-user devices are updated to
            address security issues in a timely manner. The documentation describes the process of
            providing updates to the public from the time a security flaw is reported/discovered, to
            the time an update is released. This description includes the parties involved (e.g.,
            the developer, carriers(s)) and the steps that are performed (e.g., developer testing,
            carrier testing), including worst-case time periods, before an update is made available
            to the public. </summary>
          <a-element type="D">
            <title>The developer shall provide a description in the TSS of how timely security
              updates are made to the TOE.</title>
          </a-element>
          <a-element type="C">
            <title>The description shall include the process for creating and deploying security
              updates for the TOE software.</title>
            <note>The software to be described includes the operating systems of the application
              processor and the baseband processor, as well as any firmware and applications. The
              process description includes the TOE developer processes as well as any third-party
              (carrier) processes. The process description includes each deployment mechanism (e.g.,
              over-the-air updates, per-carrier updates, downloaded updates).</note>
          </a-element>
          <a-element type="C">
            <title>The description shall express the time window as the length of time, in days,
              between public disclosure of a vulnerability and the public availability of security
              updates to the TOE.</title>
            <note> The total length of time may be presented as a summation of the periods of time
              that each party (e.g., TOE developer, mobile carrier) on the critical path consumes.
              The time period until public availability per deployment mechanism may differ; each is
              described.</note>
          </a-element>
          <a-element type="C">
            <title>The description shall include the mechanisms publicly available for reporting
              security issues pertaining to the TOE. </title>
            <note>The reporting mechanism could include web sites, email addresses, as well as a
              means to protect the sensitive nature of the report (e.g., public keys that could be
              used to encrypt the details of a proof-of-concept exploit).</note>
          </a-element>
          <a-element type="C">
            <title>The description shall include where users can seek information about the
              availability of new updates including details (e.g. CVE identifiers) of the specific
              public vulnerabilities corrected by each update. </title>
            <note>The purpose of providing this information is so that users and enterprises can
              determine which devices are susceptible to publicly known vulnerabilities so that they
              can make appropriate risk decisions, such as limiting access to enterprise resources
              until updates are installed. </note>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets all requirements
              for content and presentation of evidence. </title>
            <aactivity> The evaluator shall verify that the TSS contains a description of the timely
              security update process used by the developer to create and deploy security updates.
              The evaluator shall verify that this description addresses the TOE OS, the firmware,
              and bundled applications, each. The evaluator shall also verify that, in addition to
              the TOE developer’s process, any carrier or other third-party processes are also
              addressed in the description. The evaluator shall also verify that each mechanism for
              deployment of security updates is described. <htm:br/><htm:br/> The evaluator shall
              verify that, for each deployment mechanism described for the update process, the TSS
              lists a time between public disclosure of a vulnerability and public availability of
              the security update to the TOE patching this vulnerability, to include any third-party
              or carrier delays in deployment. The evaluator shall verify that this time is
              expressed in a number or range of days. <htm:br/><htm:br/> The evaluator shall verify
              that this description includes the publicly available mechanisms (including either an
              email address or website) for reporting security issues related to the TOE. The
              evaluator shall verify that the description of this mechanism includes a method for
              protecting the report either using a public key for encrypting email or a trusted
              channel for a website. <htm:br/><htm:br/> The evaluator shall verify that the
              description includes where users can seek information about the availability of new
              security updates including details of the specific public vulnerabilities corrected by
              each update. The evaluator shall verify that the description includes the minimum
              amount of time that the TOE is expected to be supported with security updates, and the
              process by which users can seek information about when the TOE is no longer expected
              to receive security updates. </aactivity>
          </a-element>
        </a-component>
      </section>
      <section id="ate" title="Class ATE: Tests"> Testing is specified for functional aspects of
        the system as well as aspects that take advantage of design or implementation weaknesses.
        The former is done through the ATE_IND family, while the latter is through the AVA_VAN
        family. At the assurance level specified in this PP, testing is based on advertised
        functionality and interfaces with dependency on the availability of design information. One
        of the primary outputs of the evaluation process is the test report as specified in the
        following requirements. <htm:br/><htm:br/> Since many of the APIs are not exposed at the
        user interface (e.g., touch screen), the ability to stimulate the necessary interfaces
        requires a developer’s test environment. This test environment will allow the evaluator, for
        example, to access APIs and view file system information that is not available on consumer
        Mobile Devices. <a-component cc-id="ate_ind.1" name="Independent Testing – Conformance">
          <summary>Testing is performed to confirm the functionality described in the TSS as well as
            the administrative (including configuration and operational) documentation provided. The
            focus of the testing is to confirm that the requirements specified in <xref
              to="sfr"/> being met, although some additional testing is specified for SARs in
              <xref to="sar"/>. The Evaluation Activities identify the additional testing
            activities associated with these components. The evaluator produces a test report
            documenting the plan for and results of testing, as well as coverage arguments focused
            on the platform/TOE combinations that are claiming conformance to this PP. </summary>
          <a-element type="D">
            <title>The developer shall provide the TOE for testing.</title>
          </a-element>
          <a-element type="C">
            <title>The TOE shall be suitable for testing.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets
              all requirements for content and presentation of evidence.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall test a subset of the TSF to confirm that the TSF operates as
              specified.</title>
            <aactivity>The evaluator shall prepare a test plan and report documenting the testing
              aspects of the system. The test plan covers all of the testing actions contained in
              the <xref to="CEM"/> and the body of this PP’s Evaluation Activities. While it is
              not necessary to have one test case per test listed in an evaluation activity, the
              evaluator must document in the test plan that each applicable testing requirement in
              the ST is covered. <htm:br/><htm:br/> The test plan identifies the platforms to be
              tested, and for those platforms not included in the test plan but included in the ST,
              the test plan provides a justification for not testing the platforms. This
              justification must address the differences between the tested platforms and the
              untested platforms, and make an argument that the differences do not affect the
              testing to be performed. It is not sufficient to merely assert that the differences
              have no affect; rationale must be provided. If all platforms claimed in the ST are
              tested, then no rationale is necessary. <htm:br/><htm:br/> The test plan describes the
              composition of each platform to be tested, and any setup that is necessary beyond what
              is contained in the AGD documentation. It should be noted that the evaluator is
              expected to follow the AGD documentation for installation and setup of each platform
              either as part of a test or as a standard pre-test condition. This may include special
              test drivers or tools. For each driver or tool, an argument (not just an assertion)
              should be provided that the driver or tool will not adversely affect the performance
              of the functionality by the TOE and its platform. This also includes the configuration
              of the cryptographic engine to be used. The cryptographic algorithms implemented by
              this engine are those specified by this PP and used by the cryptographic protocols
              being evaluated (IPsec, TLS/HTTPS, SSH). <htm:br/><htm:br/> The test plan identifies
              high-level test objectives as well as the test procedures to be followed to achieve
              those objectives. These procedures include expected results. The test report (which
              could just be an annotated version of the test plan) details the activities that took
              place when the test procedures were executed, and includes the actual results of the
              tests. This shall be a cumulative account, so if there was a test run that resulted in
              a failure; a fix installed; and then a successful re-run of the test, the report would
              show a "fail" and "pass" result (and the supporting details), and not just the "pass"
              result.</aactivity>
          </a-element>
        </a-component>
      </section>
      <section id="ava" title="Class AVA: Vulnerability Assessment"> For the current generation
        of this protection profile, the evaluation lab is expected to survey open sources to
        discover what vulnerabilities have been discovered in these types of products. In most
        cases, these vulnerabilities will require sophistication beyond that of a basic attacker.
        Until penetration tools are created and uniformly distributed to the evaluation labs, the
        evaluator will not be expected to test for these vulnerabilities in the TOE. The labs will
        be expected to comment on the likelihood of these vulnerabilities given the documentation
        provided by the vendor. This information will be used in the development of penetration
        testing tools and for the development of future protection profiles.
	<a-component cc-id="ava_van.1" name="Vulnerability Survey">
          <a-element type="D">
            <title>The developer shall provide the TOE for testing.</title>
          </a-element>
          <a-element type="C">
            <title>The TOE shall be suitable for testing.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall confirm that the information provided meets all requirements
              for content and presentation of evidence.</title>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall perform a search of public domain sources to identify
              potential vulnerabilities in the TOE.</title>
            <note role="application">Public domain sources include the Common Vulnerabilities and
              Exposures (CVE) dictionary for publicly-known vulnerabilities. </note>
          </a-element>
          <a-element type="E">
            <title>The evaluator shall conduct penetration testing, based on the identified
              potential vulnerabilities, to determine that the TOE is resistant to attacks performed
              by an attacker possessing Basic attack potential.</title>
            <aactivity>The evaluator shall generate a report to document their findings with respect
              to this requirement. This report could physically be part of the overall test report
              mentioned in ATE_IND, or a separate document. The evaluator performs a search of
              public information to find vulnerabilities that have been found in mobile devices and
              the implemented communication protocols in general, as well as those that pertain to
              the particular TOE. The evaluator documents the sources consulted and the
              vulnerabilities found in the report. <htm:br/><htm:br/> For each vulnerability found,
              the evaluator either provides a rationale with respect to its non-applicability, or
              the evaluator formulates a test (using the guidelines provided in ATE_IND) to confirm
              the vulnerability, if suitable. Suitability is determined by assessing the attack
              vector needed to take advantage of the vulnerability. If exploiting the vulnerability
              requires expert skills and an electron microscope, for instance, then a test would not
              be suitable and an appropriate justification would be formulated.</aactivity>
          </a-element>
        </a-component>
      </section>
    </section>
```
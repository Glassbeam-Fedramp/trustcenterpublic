# Glassbeam Federal Public Trust Center

<!-- FEDRAMP_20X_SOURCE_OF_TRUTH_BEGIN
{
  "$schema": "https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json",
  "serviceIdentification": {
    "fedRampPackageId": "FR2234334891",
    "ueiNumber": "LZN5WRC2RW53",
    "providerName": "Glassbeam, Inc.",
    "serviceName": "Glassbeam Clinsights",
    "serviceAcronym": "Glassbeam Clinsights",
    "serviceDescription": "Glassbeam's Clinsights™ solutions transform healthcare operations through actionable insights. The patented cloud-based platform transforms and analyzes multi-structured machine and sensor log data, and uses Artificial Intelligence (AI) to improve healthcare performance and efficiency.\n\n- **Service model:** Software as a Service (SaaS), hosted on Amazon Web Services (us-east-1 primary, us-west-1 disaster recovery).\n- **Data ingestion:** Agency collector servers send log files by SFTP over an AWS Site-to-Site VPN. The platform parses the data and stores it in Kafka, Solr, Cassandra and Vertica.\n- **User access:** Users reach the web application (Explorer, Logvault, Rules & Alerts, and Tableau dashboards) over HTTPS with TLS 1.2 or higher. They sign in through PingFederate single sign-on, federated with Microsoft Entra ID, using multi-factor authentication.\n- **Security categorization:** FIPS 199 Moderate; Digital Identity Level IAL2/AAL2/FAL2.",
    "certificationType": "Rev5",
    "certificationPath": "Agency",
    "certificationClass": "C",
    "website": "https://www.glassbeam.com",
    "logo": "https://www.glassbeam.com/wp-content/uploads/2022/04/logo.svg"
  },
  "serviceProperties": {
    "serviceType": [
      "SaaS"
    ],
    "deploymentModel": "Government Community Cloud",
    "businessCategory": [
      "Analytics",
      "Data Management",
      "Health & Wellness",
      "Operations Management"
    ],
    "trustCenter": {
      "repositoryType": [
        "Trust Center"
      ],
      "url": "https://github.com/Glassbeam-Fedramp/trustcenterpublic/blob/main/README.md",
      "repositoryDescription": "Glassbeam Federal Public Trust Center. Publishes this Certification Package Overview for Glassbeam Clinsights. Non-public FedRAMP package materials are held in a separate private Glassbeam Federal Trust Center repository.",
      "authenticationRequired": false,
      "accessRequestInstructions": "The public trust center needs no sign-in. To request access to the private Glassbeam Federal Trust Center, open a \"Private FedRAMP Trust Center access request\" issue at https://github.com/Glassbeam-Fedramp/trustcenterpublic/issues/new/choose. Requests are accepted only from glassbeam.com, sunstonesecure.com, .gov and .mil email addresses."
    }
  },
  "contactInformation": [
    {
      "contactType": "Security",
      "contactName": "Ashok Agarwal, VP Security and Compliance",
      "contactEmail": "ashok@glassbeam.com",
      "contactPhone": "408-740-4620"
    },
    {
      "contactType": "Security",
      "contactName": "Glassbeam FedRAMP Security",
      "contactEmail": "fedramp-security@glassbeam.com"
    },
    {
      "contactType": "Sales",
      "contactName": "Glassbeam Sales",
      "contactEmail": "sales@glassbeam.com"
    }
  ],
  "assessor": {
    "name": "Linford & Company",
    "assessorID": "140531"
  },
  "advisors": [
    {
      "name": "SunStone Secure"
    }
  ],
  "certifiedServices": [
    {
      "serviceName": "Glassbeam Clinsights",
      "serviceDescription": "Cloud analytics platform for healthcare operations: SFTP log ingestion, parsing and storage, rules and alerts, log search (Explorer, Logvault), and Tableau dashboards and reports, delivered as SaaS from AWS.",
      "dateAvailable": "2025-05-23"
    }
  ],
  "thirdPartyInformationResources": {
    "certified": [
      {
        "fedRampCertifiedThirdPartyInformationResource": "AMAZONEW",
        "useCase": "Amazon - AWS US East/West (Moderate). Infrastructure hosting for the whole system (us-east-1 primary, us-west-1 disaster recovery): Amazon EC2, EBS, S3 and S3 Glacier, VPC with security groups and network ACLs, Site-to-Site VPN for agency data ingest, IAM, KMS, Secrets Manager, Certificate Manager, CloudTrail, CloudWatch, Config, GuardDuty, Security Hub, Inspector, Systems Manager, Lambda, EventBridge, SNS, SES, OpenSearch Service, QuickSight, CloudFormation, Organizations and Time Sync Service."
      },
      {
        "fedRampCertifiedThirdPartyInformationResource": "MSO365MT",
        "useCase": "Microsoft Office 365 & Supporting Services (Moderate). Microsoft Entra ID is the central identity provider for workforce single sign-on and the SAML identity provider behind PingFederate and AWS console federation. Microsoft Authenticator provides MFA. Teams and SharePoint are used for collaboration, documentation and alert notification."
      },
      {
        "fedRampCertifiedThirdPartyInformationResource": "FR1814276801",
        "useCase": "Tenable Government Solutions (Tenable.io, Moderate). Authenticated vulnerability scanning of in-boundary hosts and the web application."
      },
      {
        "fedRampCertifiedThirdPartyInformationResource": "FR1912662229",
        "useCase": "KnowBe4 (LI-SaaS/Low). Security awareness training for all Glassbeam personnel."
      },
      {
        "fedRampCertifiedThirdPartyInformationResource": "FR1812058188",
        "useCase": "GitHub (Enterprise Cloud, LI-SaaS/Low). Source code and infrastructure-as-code repository, GitHub Actions CI/CD, Dependabot and Advanced Security code scanning, and GitHub Issues for change management, POA&M tracking and incident tracking."
      },
      {
        "fedRampCertifiedThirdPartyInformationResource": "FR1807853629A",
        "useCase": "CrowdStrike Falcon (High). Endpoint detection and response on servers and staff endpoints. Findings are forwarded to AWS Security Hub."
      }
    ],
    "nonCertified": [
      {
        "name": "InstaScreen",
        "provider": "MeridianLink, Inc.",
        "useCase": "Background screening and identity verification for personnel onboarding."
      },
      {
        "name": "Checkr",
        "provider": "Checkr, Inc.",
        "useCase": "Background checks and employment screening for personnel onboarding."
      }
    ]
  }
}
FEDRAMP_20X_SOURCE_OF_TRUTH_END -->

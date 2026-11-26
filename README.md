
# AWS and Microsoft Azure SSO Integration

## Project Overview

This project demonstrates the implementation of Single Sign-On (SSO)
between Microsoft Azure and Amazon Web Services (AWS).

Microsoft Azure was configured as the identity provider (IdP) for
the AWS environment, enabling users to authenticate to AWS using
their Azure credentials.

Automatic provisioning was enabled to synchronize user identity
information between Azure and AWS. The integration was validated
by testing SSO authentication and provisioning with a test user
in the Azure environment.

## Objectives

- Integrate Microsoft Azure with AWS for federated authentication
- Configure Azure as the identity provider for AWS
- Enable Single Sign-On (SSO) using SAML 2.0
- Configure automatic user provisioning
- Validate authentication and provisioning using a test user

## Technologies Used

- Microsoft Azure / Microsoft Entra ID
- Amazon Web Services (AWS)
- AWS IAM Identity Center
- SAML 2.0
- SCIM automatic provisioning

## Implementation

### 1. Identity Provider Configuration

Configured Microsoft Azure as the external identity provider
for the AWS environment. 

Established the SAML-based trust relationship between Azure
and AWS to enable federated authentication.

### 2. Single Sign-On Configuration

Configured the SSO integration to allow users to access AWS
through their Azure identity.

This enabled centralized authentication using Azure credentials
rather than requiring users to maintain separate AWS sign-in
credentials.

### 3. Automatic User Provisioning

Enabled automatic provisioning to synchronize user identity
information from Azure to AWS.

Configured the provisioning integration to support automated
user lifecycle management and reduce manual account creation.

### 4. Authentication and Provisioning Testing

Created and utilized a test user in the Azure environment
to validate the integration.

Testing included:

- Verifying successful SSO authentication from Azure to AWS
- Confirming the test user's provisioning into AWS
- Validating that the federated identity integration functioned
  as expected

## Architecture

Microsoft Azure / Entra ID
        |
        | SAML 2.0 Authentication
        |
        v
AWS IAM Identity Center
        |
        | AWS Access
        |
        v
AWS Environment

User provisioning was configured separately through
SCIM to synchronize identity information from Azure
to AWS IAM Identity Center.

## Results

- Successfully integrated Azure as the identity provider
  for AWS
- Enabled federated SSO authentication
- Configured automatic user provisioning
- Validated the integration using an Azure test user
- Demonstrated centralized identity management across
  cloud environments

## Skills Demonstrated

- Cloud identity and access management (IAM)
- Identity federation
- SAML 2.0 authentication
- SCIM user provisioning
- Microsoft Entra ID configuration
- AWS IAM Identity Center
- SSO troubleshooting and validation
- Cross-cloud identity integration

## Security Considerations

- Follow the principle of least privilege when assigning
  AWS access permissions
- Restrict access to authorized users and groups
- Protect SAML certificates and provisioning credentials (Idp Metadata)
- Monitor authentication and provisioning activity
- Validate user access and account deprovisioning behavior

## Conclusion

This project demonstrates the integration of Microsoft
Azure identity services with AWS to establish centralized
authentication and automated identity provisioning.

The implementation provides hands-on experience with
cross-cloud identity federation and enterprise SSO.

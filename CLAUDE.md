# CLAUDE.md - AI Assistant Guide for Azure Repository

**Last Updated:** 2025-11-14
**Repository:** Azure
**Purpose:** Comprehensive Azure knowledge base and reference documentation

---

## 📋 Repository Overview

This repository serves as a comprehensive knowledge base for Azure (Microsoft Azure), covering cloud services, development workflows, infrastructure, and best practices. The repository is currently in its initial setup phase.

### Current State
- **Status:** Early stage / Setup phase
- **Files:** README.md only
- **Branch Strategy:** Feature branches with `claude/` prefix for AI-assisted development

---

## 🏗️ Recommended Repository Structure

As this repository grows, follow this organization structure:

```
/Azure
├── README.md                    # Main entry point and overview
├── CLAUDE.md                    # This file - AI assistant guidelines
├── docs/                        # Documentation
│   ├── getting-started/         # Beginner guides
│   ├── services/                # Azure service documentation
│   ├── architecture/            # Architecture patterns
│   ├── security/                # Security best practices
│   └── cost-optimization/       # Cost management guides
├── examples/                    # Code examples and samples
│   ├── terraform/               # Infrastructure as Code
│   ├── arm-templates/           # ARM templates
│   ├── bicep/                   # Bicep templates
│   ├── powershell/              # PowerShell scripts
│   ├── cli/                     # Azure CLI examples
│   └── sdk/                     # SDK examples (Python, .NET, etc.)
├── scripts/                     # Automation scripts
│   ├── deployment/              # Deployment automation
│   ├── monitoring/              # Monitoring scripts
│   └── management/              # Management utilities
├── templates/                   # Reusable templates
│   ├── quickstarts/             # Quick start templates
│   └── production/              # Production-ready templates
└── resources/                   # Additional resources
    ├── cheatsheets/             # Quick reference guides
    ├── diagrams/                # Architecture diagrams
    └── links.md                 # External resources
```

---

## 🎯 Development Workflows

### Content Creation Process

1. **Research Phase**
   - Identify the Azure topic or service to document
   - Review official Microsoft documentation
   - Check for current best practices and updates

2. **Documentation Phase**
   - Create structured markdown files
   - Include practical examples
   - Add code snippets with syntax highlighting
   - Include diagrams where helpful

3. **Validation Phase**
   - Verify technical accuracy
   - Test code examples
   - Check for deprecated features
   - Validate against current Azure API versions

4. **Review Phase**
   - Ensure clarity and completeness
   - Check for consistency with existing content
   - Update cross-references and links

### Git Workflow

#### Branch Naming Convention
- Feature branches: `claude/claude-md-<session-id>`
- Documentation updates: `docs/<topic-name>`
- Example additions: `examples/<service-name>`
- Bug fixes: `fix/<description>`

#### Commit Messages
Follow conventional commit format:
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `docs`: Documentation changes
- `feat`: New features or examples
- `fix`: Bug fixes or corrections
- `refactor`: Restructuring without changing behavior
- `chore`: Maintenance tasks
- `test`: Adding or updating tests

**Examples:**
```
docs(compute): add Azure VM sizing guide
feat(examples): add Terraform AKS deployment
fix(scripts): correct Azure CLI authentication
```

---

## 📝 Documentation Conventions

### File Naming
- Use kebab-case: `azure-storage-best-practices.md`
- Be descriptive: `deploying-web-apps-with-app-service.md`
- Include service names: `cosmos-db-partitioning-strategies.md`

### Markdown Standards

#### Headers
```markdown
# Main Title (H1) - Used once per file
## Major Sections (H2)
### Subsections (H3)
#### Details (H4)
```

#### Code Blocks
Always specify language for syntax highlighting:

````markdown
```bash
az group create --name myResourceGroup --location eastus
```

```terraform
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "East US"
}
```

```python
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient

credential = DefaultAzureCredential()
blob_service_client = BlobServiceClient(account_url, credential=credential)
```
````

#### Links and References
- Use relative links for internal docs: `[Storage Guide](./docs/services/storage.md)`
- Use descriptive link text: `[Azure CLI Documentation](https://docs.microsoft.com/cli/azure/)`
- Include reference sections at the end of documents

#### Admonitions
Use blockquotes for important notes:

```markdown
> **Note:** This feature is currently in preview.

> **Warning:** This operation cannot be undone.

> **Tip:** Use managed identities instead of service principals when possible.
```

---

## 🔧 Technical Conventions

### Azure Service Naming
- Use official Azure service names
- Include abbreviations in parentheses on first use: "Azure Kubernetes Service (AKS)"
- Be consistent with capitalization

### Code Examples

#### Requirements
1. **Complete and Runnable**: Examples should work as-is or with minimal setup
2. **Documented**: Include comments explaining key concepts
3. **Best Practices**: Follow Azure recommended practices
4. **Error Handling**: Include appropriate error handling
5. **Authentication**: Use managed identities or DefaultAzureCredential when possible

#### Template Structure
```python
"""
Description: Brief description of what this example does
Requirements: List prerequisites
Azure Services: List Azure services used
"""

# Import statements
from azure.identity import DefaultAzureCredential

# Configuration
RESOURCE_GROUP = "example-rg"
LOCATION = "eastus"

# Main logic with comments
def main():
    # Authenticate using DefaultAzureCredential
    credential = DefaultAzureCredential()

    # Your code here
    pass

if __name__ == "__main__":
    main()
```

### Infrastructure as Code

#### Terraform
- Use Terraform 1.0+ syntax
- Include required providers
- Use variables for configuration
- Include outputs for important values
- Add comments explaining resources

#### ARM Templates / Bicep
- Use Bicep when possible (more readable)
- Include parameter descriptions
- Use secure parameters for secrets
- Validate templates before committing

---

## 🤖 AI Assistant Guidelines

### When Adding Content

1. **Check for Existing Content**
   - Search for related documentation before creating new files
   - Update existing content rather than duplicating
   - Maintain consistency with established patterns

2. **Verify Current Information**
   - Check Azure documentation for latest features
   - Verify API versions and SDK versions
   - Note preview vs. GA status of features
   - Include last verified date in documentation

3. **Structure for Clarity**
   - Start with overview and prerequisites
   - Build from simple to complex examples
   - Include troubleshooting sections
   - Add links to official documentation

4. **Code Quality**
   - Test examples when possible
   - Follow language-specific best practices
   - Include error handling
   - Use secure coding practices
   - Avoid hardcoded credentials (use environment variables or key vault)

### When Making Changes

1. **Use TodoWrite Tool**
   - Track multi-step documentation tasks
   - Plan content structure before writing
   - Mark completion of sections

2. **Commit Frequently**
   - Commit logical units of work
   - Write clear commit messages
   - Don't batch unrelated changes

3. **Consider the Audience**
   - Assume varying levels of Azure knowledge
   - Explain acronyms and concepts
   - Provide both beginner and advanced content
   - Link to prerequisite knowledge

### Content Review Checklist

Before committing new content, verify:

- [ ] Technical accuracy (service names, APIs, features)
- [ ] Code examples are complete and functional
- [ ] Links are valid (internal and external)
- [ ] Formatting follows markdown conventions
- [ ] File is in the correct directory
- [ ] Cross-references are updated
- [ ] No sensitive information (credentials, subscription IDs)
- [ ] Consistent tone and style
- [ ] Spell check completed
- [ ] License/attribution if using external content

---

## 🔐 Security Guidelines

### What NOT to Commit

**Never commit:**
- Subscription IDs
- Tenant IDs (in examples, use placeholder: `your-tenant-id`)
- API keys or secrets
- Connection strings with embedded credentials
- Personal access tokens
- Service principal credentials

### What TO Use Instead

1. **Environment Variables**
   ```bash
   export AZURE_SUBSCRIPTION_ID="your-subscription-id"
   export AZURE_TENANT_ID="your-tenant-id"
   ```

2. **Configuration Files** (add to .gitignore)
   ```json
   {
     "subscriptionId": "your-subscription-id",
     "resourceGroup": "your-resource-group"
   }
   ```

3. **Placeholders in Examples**
   ```terraform
   subscription_id = var.subscription_id  # Set in terraform.tfvars (gitignored)
   ```

4. **Azure Key Vault References**
   ```bash
   # Good practice - retrieve from Key Vault
   SECRET=$(az keyvault secret show --name MySecret --vault-name MyVault --query value -o tsv)
   ```

---

## 📚 Recommended Topics to Cover

### Core Services
- Compute (VMs, App Service, AKS, Functions, Container Apps)
- Storage (Blob, Files, Queue, Table, Disk)
- Networking (VNet, Load Balancer, Application Gateway, Front Door)
- Databases (SQL Database, Cosmos DB, MySQL, PostgreSQL)
- Identity (Entra ID, Managed Identities)

### Development
- Azure SDK usage (Python, .NET, Java, JavaScript)
- Azure CLI and PowerShell
- CI/CD with Azure DevOps and GitHub Actions
- Local development with Azurite

### Infrastructure
- Infrastructure as Code (Terraform, ARM, Bicep)
- Resource organization and tagging
- Resource naming conventions
- Policy and governance

### Operations
- Monitoring and alerting (Azure Monitor, Log Analytics)
- Cost management and optimization
- Backup and disaster recovery
- Security and compliance

### Advanced Topics
- Landing zones and enterprise-scale architecture
- Hub-and-spoke networking
- Zero trust security model
- Multi-region deployments
- Microservices architectures

---

## 🌟 Content Quality Standards

### Documentation Must Include

1. **Clear Purpose**: What problem does this solve?
2. **Prerequisites**: What do readers need before starting?
3. **Step-by-Step Instructions**: Clear, numbered steps
4. **Code Examples**: Working, tested examples
5. **Expected Results**: What success looks like
6. **Troubleshooting**: Common issues and solutions
7. **References**: Links to official documentation
8. **Last Updated**: Date when content was verified

### Example Quality Template

```markdown
# [Topic Name]

**Last Verified:** 2025-11-14
**Service Status:** GA / Preview
**Estimated Time:** 15 minutes

## Overview
Brief description of what this guide covers and why it matters.

## Prerequisites
- Azure subscription
- Azure CLI 2.50.0 or later
- [Other requirements]

## What You'll Learn
- Point 1
- Point 2
- Point 3

## Step-by-Step Guide

### Step 1: [Action]
Description and explanation.

```bash
# Command with comments
az group create --name myResourceGroup --location eastus
```

**Expected Output:**
```json
{
  "id": "/subscriptions/.../resourceGroups/myResourceGroup",
  "location": "eastus",
  "name": "myResourceGroup"
}
```

[Continue with more steps...]

## Verification
How to verify everything worked correctly.

## Troubleshooting
Common issues and solutions.

## Clean Up
How to remove resources created during the guide.

## Next Steps
- Related guide 1
- Related guide 2

## References
- [Official Azure Documentation](link)
- [Related Resource](link)
```

---

## 🚀 Quick Start for AI Assistants

### Creating New Documentation

1. **Determine the topic and scope**
2. **Check for existing related content**
3. **Create the file in appropriate directory**
4. **Follow the quality template above**
5. **Test any code examples**
6. **Commit with descriptive message**

### Example Workflow

```bash
# Check current structure
ls -R docs/

# Create new documentation
# (Use Write tool for new file)

# Verify the content
# (Use Read tool to review)

# Stage and commit
git add docs/services/new-service-guide.md
git commit -m "docs(services): add comprehensive guide for [service]"

# Push to feature branch
git push -u origin claude/claude-md-<session-id>
```

---

## 📖 Additional Resources

### Official Documentation
- [Azure Documentation](https://docs.microsoft.com/azure/)
- [Azure Architecture Center](https://docs.microsoft.com/azure/architecture/)
- [Azure Code Samples](https://docs.microsoft.com/samples/browse/?products=azure)
- [Azure Updates](https://azure.microsoft.com/updates/)

### Community Resources
- [Azure GitHub Repos](https://github.com/Azure)
- [Azure Blog](https://azure.microsoft.com/blog/)
- [Azure YouTube Channel](https://www.youtube.com/c/MicrosoftAzure)

### Learning Paths
- [Microsoft Learn - Azure](https://docs.microsoft.com/learn/azure/)
- [Azure Certifications](https://docs.microsoft.com/learn/certifications/)

---

## 🔄 Maintenance

### Regular Updates
- Review content quarterly for accuracy
- Update API versions and SDK versions
- Check for deprecated features
- Add new Azure services as they reach GA
- Update examples with current best practices

### Version Tracking
When a significant change is made:
1. Update the "Last Updated" or "Last Verified" date
2. Note breaking changes if any
3. Update related documentation
4. Check cross-references

---

## 📞 Contact & Contribution

This is an AI-assisted documentation repository. When working on this repository:

- Follow the conventions outlined in this guide
- Prioritize accuracy and clarity
- Test all code examples when possible
- Keep security best practices in mind
- Update this CLAUDE.md file as the repository evolves

---

## 📜 Version History

| Date | Change | Description |
|------|--------|-------------|
| 2025-11-14 | Initial creation | Created comprehensive CLAUDE.md with repository structure, conventions, and guidelines |

---

**Remember:** This repository aims to be a comprehensive, accurate, and helpful resource for Azure users of all skill levels. Every contribution should add value and maintain high quality standards.

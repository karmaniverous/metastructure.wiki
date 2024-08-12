## Contents

<!-- toc -->

- [About the Template Repo](#about-the-template-repo)
- [Beta Warning!](#beta-warning)
- [Design Principles](#design-principles)
- [Getting Started](#getting-started)

<!-- tocstop -->

## About the Template Repo

Metastructure is a powerful IDEA, but the tool itself is fairly simple. The real magic is in the templates you create to generate your infrastructure code.

That's what the [Metastructure Template Repo](https://github.com/karmaniverous/metastructure-template) is all about: providing an enterprise-grade reference infrastructure that can serve as a robust starting point for your own projects.

## Beta Warning!

Early days for Metastructure! The tool works perfectly, but the [Metastructure Template Repo](https://github.com/karmaniverous/metastructure-template) is still a work in progress.

If you are reading this notice, there are features described in this documentation that are not yet implemented in the Template Repo, and there are features in the Template Repo that are not yet documented here.

I'll have all that sorted very soon. Meanwhile, if you discover a discrepancy or just have a question, please [open a discussion](https://github.com/karmaniverous/metastructure/discussions)!

## Design Principles

Elsewhere we discussed the [Design Principles](https://github.com/karmaniverous/metastructure/wiki#design-principles) behind the Metastructure tool. Those principles are very general: they apply equally to ALL software engineering projects, and frankly you could use Metastructure to build all sorts of AWS implementations.

By contrast, the [Metastructure Template Repo](https://github.com/karmaniverous/metastructure-template) is a very SPECIFIC software engineering project. It is highly opinionated with respect to the tools and techniques it uses, and it is designed to be a reference implementation of a very specific kind of infrastructure: one that conforms to the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).

You could use Metastructure differently and still satisfy every principle laid out below. Go nuts. But we can't get started without making some choices, so these are the choices I've made.

I'm certainly open to suggestions for improvement. [Start a discussion](https://github.com/karmaniverous/metastructure/discussions) if you'd like to share a better idea!

With all that understood, the **_[Metastructure Template Repo](https://github.com/karmaniverous/metastructure-template)_** is...

- **_DRY_** − Configurations and logic are written once and only once. Similar logic is encapsulated into generic form and supported by configuration.

- **_CLEAN_** − Configurations and logic are expressed in a clear, readable, and maintainable way. The code is well-documented and well-organized.

- **_GENERIC_** − To the extent that the Template expresses a given feature—like SSO or CloudTrail logging—you should not have to modify the implementation to get it to do what you need. Configuration alone should be sufficient.

- **_EXTENSIBLE_** − To the extent that the Template does NOT express a given feature, you should have room to add configurable, generic new functionality without breaking existing implementations & features. Configuration alone should be sufficient.

- **_COMPREHENSIVE_** − To the maximum extent possible, all features required to maintain a secure, compliant, and efficient AWS infrastructure should be included and supported by configuration and automation, specifically including functions like DevOps that exceed the Terraform feature set.

We won't hit these principles every time, but they are the stars we'll steer by. If you find we've strayed off course, please [raise an issue](https://github.com/karmaniverous/metastructure/issues)!

## Getting Started

Metastructure is much more than a package you can just install and forget. It's a powerful tool that enables you to use Terraform in a new way.

So small surprise, this will take some doing. Follow these steps to get started:

1. Review [A Guided Tour](https://github.com/karmaniverous/metastructure/wiki/A-Guided-Tour) for an overview of the [Metastructure Template Repo](https://github.com/karmaniverous/metastructure-template): what are its components, why THOSE components, and how are they related?

1. Work through [Setting Up Your Dev Environment](https://github.com/karmaniverous/metastructure/wiki/Setting-Up-Your-Dev-Environment) to get your development environment ready to work with the [Metastructure Template Repo](https://github.com/karmaniverous/metastructure-template).

1. Follow the steps in [Hello, Enterprise!](https://github.com/karmaniverous/metastructure/wiki/Hello,-Enterprise!) to stand up a multi-account AWS Organization—complete with important enterprise features like SSO and CloudTrail audit logging—in about 20 minutes.

From that point, you're on your own... but you aren't ALONE. [Open a discussion](https://github.com/karmaniverous/metastructure/discussions) and tell me how it's going!

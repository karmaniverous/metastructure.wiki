This guide is intended to get you up and running with the [Metastructure Template Repo](https://github.com/karmaniverous/metastructure-template) in your local development environment. It assumes you have a basic understanding of the tools involved and are comfortable with the command line.

The assumption is that you will be working in Visual Studio Code. This is not a hard requirement, but the template contains a set of recommended VS Code extensions that will make your life easier if you use them.

Every platform is different. I'm working in Windows, but have tried to make these instructions as platform-agnostic as possible. If you run into trouble, please [open a discussion](https://github.com/karmaniverous/metastructure/discussions).

To get started, install the following tools:

- [Git](https://git-scm.com/download)

- [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)

- [TFLint](https://github.com/terraform-linters/tflint)

- [AWS CLI](https://aws.amazon.com/cli/)

- [Node.js (v20 LTS)](https://nodejs.org/en/download/package-manager) or MUCH BETTER install it with [NVM](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/)!

- [Visual Studio Code](https://code.visualstudio.com/Download)

Once you've got all this installed, clone this repo & open it in VS Code. VS Code will ask you if you'd like to install recommended extensions. Do so. If you miss this step, you can install them manually by clicking on the Extensions icon in the sidebar and searching for "Recommended".

Run the following commands to install package dependencies & git hooks:

```bash
npm i
npx install lefthook
```

Metastructure is included as a dev dependency in this package, so you can run it with `npx metastructure`. To save yourself a few keystrokes, install it globally with:

```bash
npm i -g metastructure
```

For the sake of simplicity, we'll assume you have done that. Now run this command:

```bash
metastructure -w bootstrap -g
```

You should see an output in your console that looks something like this:

```text
Workspace: bootstrap

Parsing config file... Done!

Generator Params
assume_role:     'OrganizationAccountAccessRole'
aws_profile:     'META-BOOTSTRAP'
use_local_state: true
workspace:       'bootstrap'

Generating workspace 'bootstrap'...
Generating src/bootstrap/_accounts.tf... Done!
Generating src/bootstrap/_backend.tf... Done!
Generating src/bootstrap/_outputs.tf... Done!
Generating src/bootstrap/_providers.tf... Done!
Generating src/bootstrap/_shared_config.local... Done!
Generating src/bootstrap/_s3_access_logs.tf... Done!
Generating src/bootstrap/_sso.tf... Done!
Generating src/bootstrap/_terraform.tf... Done!
Generating src/modules/global/_outputs.tf... Done!
Done!

Applying license headers...
Done!

Formatting files...
src\bootstrap\_accounts.tf
src\bootstrap\_backend.tf
src\bootstrap\_outputs.tf
src\bootstrap\_providers.tf
src\bootstrap\_s3_access_logs.tf
src\bootstrap\_sso.tf
src\modules\global\_outputs.tf
Done!
```

If you see this output, congratulations! You've just generated your `bootstrap` workspace files!

If you run into any trouble, please [open a discussion](https://github.com/karmaniverous/metastructure/discussions).

Otherwise, move on to [Hello, Enterprise!](https://github.com/karmaniverous/metastructure/wiki/Hello,-Enterprise!) and follow the instructions to stand up your AWS Organization!

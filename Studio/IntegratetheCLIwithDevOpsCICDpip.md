---
description: Orchestrate Hackolade Studio Command-Line Interface commands in DevOps CI/CD pipelines, for governance-first and code-first use cases.
seoTitle: Integrate the Hackolade CLI with CI/CD pipelines
image: lib/Metadata-as-Code infinity loop.png
---
# Integrate the CLI with DevOps CI/CD pipelines

At Hackolade, we're advocates of [Metadata-as-Code](<https://hackolade.com/metadata-as-code.html> "target=\"_blank\"").

This strategy has a business purpose to promote a shared understanding of meaning and context for data structures across business users and technical users, through the synchronization and publication of these data structures to business-facing data catalogs.

It also has a technical purpose to ensure that the evolution of data models and their schema artifacts follow the same lifecycle as application code, through their co-location in Git repository and branches.\
![Metadata-as-Code infinity loop](<lib/Metadata-as-Code infinity loop.png>)

This strategy gets executed through a combination of our [Workgroup Edition features](Repository.md) and our [Command-Line Interface](CommandLineInterface.md).

## Hackolade Studio Workgroup Edition

With the Workgroup Edition, Hackolade Studio integrates natively with the features, commands, and workflow of Git and the Git platforms: GitHub, GitLab, Bitbucket, and Azure DevOps Repos. This allows for collaboration, versioning, branching, change tracking, peer reviews, conflict resolution, etc.

In the context of Metadata-as-Code, the Workgroup Edition also allows for the co-location of data models and their schema artifacts with the corresponding application code and their respective but coordinated changes in a Git branch. Artifacts also include ALTER scripts, if applicable to the target technology, resulting from model evolutions.![Metadata-as-Code co-locate model schema code](<lib/Metadata-as-Code co-locate model schema code.png>)

## Command-Line Interface

The CLI lets you automatically generate schemas and scripts, or reverse-engineer an instance to infer the schema, or to reconcile environments and detect drifts in indexes or schemas. The CLI also lets you automatically publish documentation to a portal or data dictionary when data models evolve.

With the CLI, you can automate tasks that you would otherwise perform manually in the GUI application. Some Hackolade customers use this capability nightly in a batch process to identify attributes and structures that may have appeared in the data since the last run. During a nightly run of the reverse-engineering function, a much larger dataset can be queried as a basis for document sampling, hence making schema inference more precise. Such capability can be useful in a data governance context to properly document the semantics and publish a thorough data dictionary for end users.

The CLI can also be used in the context of compliance with privacy laws to make sure that the company does not store data that it is not supposed to store. There are many more examples of how to use this functionality.

Another common use case we've seen is to use the CLI to compare the models reverse-engineered from different environments (e.g; dev, test, integration, prod) to ensure their synchronization.

The Hackolade command line can of course be used on a stand alone machine. It can also be easily combined with a [git repository](Teamcollaboration.md) for the storage of versioned models and schema artifacts, as well as with [Docker containers](<https://github.com/hackolade/docker/tree/main/Studio> "target=\"_blank\""). Customers have been using this combination either in a push mode, triggered by saving or committing model changes, or in a pull mode, when invoked by a DevOps CI/CD pipeline or a scheduled job. See our [GitHub Actions workflow examples that run the Hackolade Studio CLI](<https://github.com/hackolade/studio-cli-github-actions-examples> "target=\"_blank\"").\
![Metadata-as-Code CLI workflow automation](<lib/Metadata-as-Code CLI workflow automation.png>)

The CLI can also be used for end-to-end synchronization of data structures with business-facing data dictionaries:\
![Metadata-as-Code pipeline orchestration](<lib/Metadata-as-Code pipeline orchestration.png>)

## CLI Orchestration

The orchestration of the commands and arguments is typically scripted, then triggered by an event or a schedule. But the sequence of steps depends on whether development has the upper hand or governance.

Organizations operate in different ways. If development has the upper hand, evolutions tend to happen in a code-first manner, and we see what we've called "retroactive data modeling" or "data modeling after-the-fact."

In other organizations, data modeling happens first, then code changes occur and are implemented in the different environments.

The Hackolade Studio CLI commands can be assembled in the sequence that best fits your exact use case.

The following use cases are useful to detect drift.  Drift detection identifies deviations of a database environment -- be it dev, test, integration, or prod -- from an expected or authoritative definition, generally the latest version of a data model, recently merged into the main branch of your repository.  Often the implication is that the differences will result in an ALTER script to be applied to database instance. The implication can also be that the baseline data model should be updated to reflect the reality of the database instance.

### Governance-first use case

In a governance-first approach, a baseline model evolves. When the branch for model changes is merged, the following steps occur:

1. Reverse-engineer the database instance using the command “revEng”
2. Compare the resulting model with the evolution of the baseline model, using the command “compMod”. This produces a “delta model”
3. From the delta model, forward-engineer the ALTER script using the command “forwEng”
4. Commit the ALTER script
5. Have a DBA review the ALTER script.

![CLI governance-first use case](<lib/CLI governance-first use case.png>)

You may want to read this [architecture article](DevOpsCICDarchitecture.md) to see the details of this diagram:

![CLI architecture in Docker containers](<lib/CLI architecture in Docker containers.png>)

### Code-first use case

In a code-first approach, the structure in the production instance evolves. Every night, a scheduled process goes through the following steps:

1. Reverse-engineer the database instance using the command “revEng”
2. Compare the resulting model with the baseline model, using the command “compMod”. This produces a “delta model” and optionally a “merged model”
3. We suggest here a manual step to review the model comparison and identify whether all changes in production are legitimate. Maybe adjustments are necessary to the code, data needs migration, etc… Produce a new merged model if necessary.
4. Commit the merged model which becomes the new baseline model

![CLI development-first use case](<lib/CLI development-first use case.png>)

### Verify the data model on pull requests

Governance teams often want every change to a data model checked against the modeling rules before a reviewer opens the pull request, the same way code quality tools check application code. They no longer depend on each modeler to run the verification by hand. With the [`verifyModel`](<https://hackolade.com/help/CommandLineInterface.html#verifyModel>) command, your Git platform can run Verify Data Model automatically each time someone opens or updates a pull request, for example with GitHub Actions, GitLab CI/CD, Azure Pipelines or Bitbucket Pipelines:

1. A modeler commits changes to a data model on a branch, and opens a pull request.
2. The pull request triggers a workflow that runs the `verifyModel` command on the data model.
3. The result shows on the pull request as a check: passed when the data model complies with the rules, failed when it does not. The platform reads the [exit code](<https://hackolade.com/help/CommandLineInterface.html#Exit%20codes>) of the command to decide, and with `--failOn` you choose whether warnings fail the check too, or only errors. With `--report`, the workflow can keep the CSV report of the failures with the results of the run, so the modeler knows what to fix.
4. In the settings of your Git platform, make this check required: the pull request cannot be merged until the data model complies with the rules, and reviewers only look at data models that already pass them.

The workflow runs the CLI on a machine where Hackolade Studio is installed, or in a [Docker container](<https://github.com/hackolade/docker/tree/main/Studio> "target=\"_blank\""), with a license that includes the CLI. Save the rules in Tools > Verify Data Model for the user account or the container that runs the CLI.

## Developing and fine-tuning the CLI commands

Many other combinations are possible, and the examples above should inspire the approach fitting your specific use case. You may want to watch a playlist of [short videos](<https://www.youtube.com/playlist?list=PLuoumc7VQje0qPX3zHa8SUaDWQg2EAT40> "target=\"_blank\"") on YouTube.

Creating the orchestration of the CLI commands with the proper arguments can be tricky so we suggest the following tips and best practices:

1. Start by executing with the GUI the different steps of the full workflows and ensure that the you can produce the expected results from the GUI application;
2. Familiarize yourself with the CLI, and start small before building up in complexity. For example, start by displaying the arguments for your command before writing a huge number of complex arguments. Also, folder paths quickly add complexity. Don't make your life too complicated at first, with complex locations or path variables without validating first that the command works well locally.
3. Divide and conquer: develop the command arguments and fine-tune each command, one at a time. And only assemble them in a script when each command has been fully validated.
4. When doing model comparisons, beware of which model is model1 and which is model2, as it has an influence on the direction of the [ALTER scripts](DeltamodelandALTERscript.md) (i.e. what object gets added or deleted), as well as on conflict resolution. We strongly suggest experimenting with the [Compare & Merge screen](Compareandmergemodels.md) to visually understand the behavior.
5. Test, test, and re-test... And validate that the output is as expected in various circumstances.

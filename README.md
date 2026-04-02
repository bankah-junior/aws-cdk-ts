# AWS CDK TypeScript Project

This repository contains an AWS Cloud Development Kit (CDK) application written in TypeScript.
Use it to define and deploy AWS infrastructure as code with version control, repeatable environments, and testable stacks.

## Overview

AWS CDK lets you model cloud resources using familiar programming constructs.
The CDK app entry point is in `bin/cdk.ts`, and stack definitions are in `lib/`.

## Prerequisites

Before working with this project, ensure you have:

- Node.js 18+ (or current LTS)
- npm 9+
- AWS CLI v2 configured (`aws configure`)
- AWS CDK CLI installed globally:

```bash
npm install -g aws-cdk
```

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Build the project:

```bash
npm run build
```

3. Synthesize the CloudFormation template:

```bash
npx cdk synth
```

## Bootstrap Your AWS Environment

CDK requires bootstrapping once per account/region before first deployment:

```bash
npx cdk bootstrap
```

For a specific environment:

```bash
npx cdk bootstrap aws://<account-id>/<region>
```

## Common Development Commands

- `npm run build` - Compile TypeScript to JavaScript
- `npm run watch` - Rebuild on file changes
- `npm run test` - Run Jest unit tests
- `npx cdk synth` - Generate CloudFormation template(s)
- `npx cdk diff` - Compare local stack with deployed stack
- `npx cdk deploy` - Deploy stack(s) to AWS
- `npx cdk destroy` - Remove deployed stack(s)

## Project Structure

```text
.
|-- bin/
|   |-- cdk.ts            # CDK app entry point
|-- lib/
|   |-- cdk-stack.ts      # Infrastructure stack definition
|-- test/
|   |-- cdk.test.ts       # Unit tests for stack logic
|-- cdk.json              # CDK app runtime configuration
|-- package.json          # Scripts and dependencies
|-- tsconfig.json         # TypeScript configuration
```

## Deployment Workflow

Recommended day-to-day flow:

1. Make infrastructure changes in `lib/cdk-stack.ts`.
2. Run `npm run build`.
3. Run `npx cdk diff` to review changes.
4. Deploy with `npx cdk deploy`.

## Testing

Run unit tests:

```bash
npm run test
```

For fast iteration during development:

```bash
npm run watch
```

## Cleanup

To remove deployed resources and avoid ongoing AWS charges:

```bash
npx cdk destroy
```

## Helpful References

- AWS CDK Developer Guide: https://docs.aws.amazon.com/cdk/v2/guide/home.html
- Workshop reference used for project setup guidance:
  https://catalog.us-east-1.prod.workshops.aws/workshops/10141411-0192-4021-afa8-2436f3c66bd8/en-US/2000-typescript-workshop/200-create-project

# AWS IAM Privilege Escalation Lab

## Overview

This project demonstrates how excessive AWS IAM permissions can create a privilege escalation pathway in a cloud environment.

The assessment was conducted in a controlled AWS lab environment to simulate how an attacker could abuse misconfigured IAM permissions to gain elevated privileges.

## Objectives

- Create a vulnerable IAM configuration
- Identify privilege escalation opportunities
- Demonstrate policy abuse
- Assess security impact
- Implement remediation
- Validate least-privilege controls

## Skills Demonstrated

- Cloud Pentesting
- AWS IAM Security Assessment
- Privilege Escalation
- AWS CLI
- Vulnerability Analysis
- Security Documentation
- Least Privilege Remediation

## Attack Scenario

A low-privileged IAM user inherited excessive permissions through group membership.

The user successfully created a highly privileged IAM policy, demonstrating a privilege escalation pathway.

## Remediation

The vulnerable permissions were removed and replaced with least-privilege access controls.

## Project Evidence

See:

- Report
- Screenshots
- CLI Logs

## Author

Yasir Abdulsalam

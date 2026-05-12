# NTU Final Year Project - CI/CD for Automatic Speech Recognition System

This repository contains my Final Year Project work to build and deploy an Automatic Speech Recognition (ASR) service to the cloud  without human intervention. The project focuses on security improvement, CI/CD integration and, scalability. Some additional features include monitoring, and transcription metadata archival.

## Project links
- [FYP report](FYP_May2026_SihJiaQi.pdf)
- [Presentation slides](FYP_Presentation_Slides.pdf)
- [Presentation video](https://youtu.be/JOnd_1Tmk1k)

## Project overview
The project creates a CI/CD pipeline for the existing ASR system.  When a developer pushes a new update to the repository, the GitHub Actions CI pipeline is automatically triggered to perform security scans and image built. ArgoCD tools are then used to automatically detect and sync the changes to the live ASR system on cloud. The live ASR system allows multiple users to perform transcription concurrently, and transcription metadata are uploaded asynchronously to S3 for long-term storage.

## Proposed architecture
![Proposed architecture](figures/cicd_framework.png)
Refer to the [report](FYP_May2026_SihJiaQi.pdf) for more details.

## Limitations of the previous system
- Manual deployments that are error-prone and hard to rollback.
- Inconsistent environments between development and production.
- Limited monitoring/logging.
- No long-term transcription storage for analysis and future model improvements.
- Sensitive credentials are store in a .env file.

## Proposed improvements
- **Security**: Secrets management for credentials; container registry access controls; security scanning.
- **CI/CD**: Automated linting, security scanning, image builds and publishing.
- **Scalability**: Kubernetes autoscaling (HPA) and cluster autoscaling support.
- **Monitoring**: Monitoring stack integration to scrpae metrics from ASR services, microservice API, and AWS infrastructures.
- **Transcription storage**: Archival of transcription metadata to Amazon S3.
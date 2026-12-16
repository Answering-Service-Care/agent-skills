---
name: answering-service-care-integration-planning
description: Choose between Zapier and External API Dispatching for an Answering Service Care message workflow and identify the prerequisites and a non-production test.
---

# Plan an ASC message integration

Identify the event that starts the workflow, the destination application, and what the person receiving the message needs to do. Clarify whether the customer needs a supported Zapier workflow or has a team that can operate a receiving API.

Read the current [Zapier guide](https://answeringservicecare.com/docs/api-reference/api-clients/zapier) and [External API Dispatching guide](https://answeringservicecare.com/docs/api-reference/api-clients/external-api-dispatching). Check each guide for its setup steps and supported payload. Use the documented direction of data flow when describing what can trigger the integration.

List the source fields, where each belongs at the destination, and how to recognize duplicate delivery. Flag missing fields or retry behavior that the guide leaves unspecified. For a custom receiver, identify who owns the endpoint and how they will confirm receipt.

Propose a test with a fictional caller and a non-production destination. Verify the expected destination record, field mapping, and duplicate handling before connecting real messages. Give the user the applicable setup guide and the specific question their ASC administrator or destination owner needs to answer.

---
node_id: "google-classroom"
title: Google Classroom
description: Manage Google Classroom courses, invitations, and user profiles.
category: integrations
subcategory: google
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- integration
- google
- classroom
- courses
- education
related_nodes:
- google-docs
- google-calendar
- google-drive-file
---


<!-- SECTION: header -->

# Google Classroom

> **Category:** Integrations | **Type:** Action Node

Manage educational courses, invitations and user profiles using the Google Classroom API. For example, retrieve course information for an automated course inventory.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- A Google Cloud project with the Google Classroom API enabled.
- OAuth credentials for an authorized Google account with suitable permissions for the selected operation.
- For a course listing example, authorize `https://www.googleapis.com/auth/classroom.courses.readonly`.

### Common parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `clientId` | string | Yes | — | OAuth client ID. |
| `clientSecret` | string | Yes | — | OAuth client secret. Store securely. |
| `redirectUri` | string | No | `http://localhost` | OAuth redirect URI. Use the redirect URI configured for the OAuth client when applicable. |
| `refreshToken` | string | No | — | OAuth refresh token, if used. Store securely. |
| `accessToken` | string | No | — | OAuth access token, if used. Store securely. |
| `operation` | enum | No | `listCourses` | Operation to perform. |

### Supported operations

| Resource | Operations |
| --- | --- |
| Courses | `listCourses`, `getCourse`, `createCourse`, `updateCourse`, `deleteCourse`, `patchCourse` |
| Invitations | `listInvitations`, `getInvitation`, `createInvitation`, `deleteInvitation`, `acceptInvitation` |
| User profiles | `getUserProfile` |

The configuration form changes according to the selected operation. The following table documents the fields visible for the demonstrated `listCourses` operation; other operation-specific fields were not inspected.

### List courses filters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `courseFilters` | object | No | Optional course search and pagination filters. |
| `courseFilters.studentId` | string | No | Filter by student identifier. |
| `courseFilters.teacherId` | string | No | Filter by teacher identifier. |
| `courseFilters.courseStates` | array | No | Filter by course states. |
| `courseFilters.pageSize` | number | No | Maximum number of courses to return per page. |
| `courseFilters.pageToken` | string | No | Pagination token returned from a previous request. |

Do not set both student and teacher filters in the same list request.

### Outputs

| Port | Description |
| --- | --- |
| Success | Operation-dependent API result. For `listCourses`, a response with a `courses` array when courses are returned, and an optional next-page token. |
| Error | Error information if the request fails. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### List accessible courses

```fusion-workflow
src: example.workflow.json
title: List accessible Google Classroom courses
```

1. Connect Manual Trigger to Google Classroom.
2. Enable the Google Classroom API in your Google Cloud project. Configure OAuth client credentials and obtain an access token with the `https://www.googleapis.com/auth/classroom.courses.readonly` scope. Supply credentials securely.
3. Select `listCourses`. Set Page Size to `1`, leaving the other course filters empty.
4. Ensure the authorized account has access to a demo course. If appropriate, create an empty demo class named `Fusion Automation Demo` in Google Classroom.
5. Run the workflow. Connect Success to Log to inspect the course information in an authorized environment.

The original Manual Trigger → Google Classroom workflow successfully returned one active course, including its name, section, room, subject and other course metadata. The Log node illustrates downstream inspection and was not separately executed. Credentials, private course identifiers, enrollment codes and group addresses are not published in this example.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [Google Docs](/docs/google-docs) – Work with classroom-related documents.
- [Google Calendar](/docs/google-calendar) – Manage calendar events.
- [Google Drive - File](/docs/google-drive-file) – Manage related Drive files.

See the [Google Classroom courses list API reference](https://developers.google.com/workspace/classroom/reference/rest/v1/courses/list) for authorization, filters and pagination.

<!-- /SECTION: related -->

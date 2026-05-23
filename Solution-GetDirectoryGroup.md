# Directory Groups report

**Solution Code**: *GetDirectoryGroup*

## Description

This report will provide the below information:

| Column Title | Description
| :--- | :---
| DisplayName | Name of the group
| Type | The Object ID of the group
| CreatedDate | Date and time when group was created
| OwnersTotal | Total number of owners
| OwnersEmail | Email address of all grou owners
| MembershipType | Dynamic or Static group
| MembersTotal | Total number of members
| MailEnabled | If group as a mailbox
| Email | Email address of the group when applicable
| SecurityEnabled | If it is defined as security group
| Visibility | Public / Private, only applicable to MS365 groups
| Description | Description of the group
| Remarks | Remarks during the creation of the report

## Requirements
| API | Delegated | Application |
| :--- | :--: | :--- |
| Microsoft Graph | User.Read <br> Group.Read.All | Group.Read.All
| RBAC | Group Administrator* | NA

*Global Reader or another admin role that could read Entra ID groups.*

## Parameters

##### [Directory Group Folter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-Directory-Groups)


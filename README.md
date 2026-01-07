Identity Governance Documentation (Sample)

1. Introduction

This document provides an overview of Identity Governance and Administration (IGA) concepts using SailPoint IdentityIQ / IdentityNow.
It explains identity objects, role concepts, and lifecycle management in a simple and practical way.

2. Identity Object

An Identity Object represents a user within SailPoint.

Key Attributes:

Name

Email

Employee ID

Department

Region

Manager

Lifecycle State (Joiner, Mover, Leaver)

Purpose:

Acts as the central identity

Links multiple application accounts

Drives access and role assignment

3. Role Concepts in SailPoint

SailPoint supports multiple role types to manage access effectively.

3.1 Organizational Role

Used for grouping identities

Based on identity attributes (Region, Department)

Does not directly grant access

Example:

Americas Organization

Europe Organization

APAC Organization

3.2 Business Role

Represents job-level access

Assigned automatically using identity attributes

Simplifies access management

Example:

HR Executive

Finance Analyst

IT Support Engineer

3.3 IT Role

Technical representation of access

Contains entitlements or access profiles

Assigned via Business Roles

Example:

TRAKK User Access

PRISM Read-Only Access

3.4 Entitlement Role

Represents a single entitlement

Lowest level of access

Mostly used internally by IT Roles

4. Role Hierarchy
   Organizational Role
   ↓
   Business Role
   ↓
   IT Role
   ↓
   Entitlements

This hierarchy ensures:

Clean access design

Easy auditing

Reduced access duplication

5. Business Role Mining
   What is Business Role Mining?

Business Role Mining analyzes identity attributes and existing access to automatically suggest roles.

Why use it?

Reduces manual role creation

Improves accuracy

Saves time

Example:

If users with:

Region = Americas

Department = Finance

➡️ System suggests Americas Finance Role

6. Lifecycle Management (Joiner–Mover–Leaver)
   Joiner

New identity created

Roles assigned automatically

Accounts provisioned

Mover

Attribute changes (Department/Region)

Old roles removed

New roles assigned

Leaver

Identity marked inactive

Access revoked

Accounts disabled

7. Example: TRAKK Application Role Setup
   Application: TRAKK (Time Sheet)

Business Role:

TRAKK User

IT Roles:

TRAKK Employee Access

TRAKK Manager Access

Entitlements:

Create Timesheet

Approve Timesheet

View Reports

8. Benefits of Role-Based Access Control

Standardized access

Improved compliance

Reduced manual effort

Easier certifications

Better audit readiness

9. Conclusion

Using Identity Objects, Roles, and Lifecycle Management, SailPoint provides a scalable and secure approach to identity governance.
This structured model ensures the right user has the right access at the right time.

10. References

SailPoint Product Documentation

Identity Governance Best Practices

Internal Project Learnings

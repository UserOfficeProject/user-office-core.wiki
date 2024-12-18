## Introduction
The new Invite System replaces the old placeholder-based redeem code mechanism. This redesign aligns with our long-term goal of removing placeholder user data and removing user management responsibility from  the UserOffice project.

The purpose of invite code system feature is to allow configuring a user's permissions **before** they are registered in our system.

## What is an Invite Code?
An invite code is a unique 12 character alphanumeric identifier generated to invite a user and associate specific claims with them.

- Claims represent structured data, such as assigning roles, adding users as co-proposers, or other attributes.

Key Points:
- Invite codes are stored in the invite_codes table.
- Claims are stored in related tables (role_invites, co-proposer_invites and other tables that can be added to extend the invite functionality).

### ER model
<img src="https://github.com/user-attachments/assets/09528a78-1d24-4e40-b5f5-dc6a20c90068" alt="ER Model" width="700"/>

# Accounts and Orca · 1.03

[简体中文](ACCOUNTS.md) · [English](ACCOUNTS.en.md) · [Home](../README.en.md)

![Simulated slots](images/EN-page-7.png)

## Use B in Orca

1. Quit the previous build. Keep each app in a separate folder and run only one at a time. They share local data. See [Installation](../INSTALL.en.md).
2. Choose B in Accounts and sign in to Claude Desktop. Keep A.
3. Open Orca. In Settings → Integrations, choose Add Orca account and complete the official Terminal login. Skip this if B is already managed.
4. Refresh, verify the masked identity and ID suffix, then bind B. For A, verify the system identity with /status in system Claude Code before linking. Verify it again if another utility changes the default.
5. Enable integration and following, then sync the current slot. Successful manual switches and automatic launches now request the mapped account. If offline, open Orca and refresh. Unbound slots leave the prior selection in place.
6. Refresh Orca’s provider accounts panel and check a new session. Existing agents retain their identities. A check mark indicates the last selection read back. This CLI has no separate quota query. Unavailable usage does not establish a free plan or exhausted quota. External auto-switching may change selection.

## Sign out and sign back in

Under Manage, open the Desktop slot and sign out from the official profile menu. For Claude Code, verify the identity in Terminal before entering LOGIN or the displayed logout confirmation. If only a third-party dispatcher is installed, use that tool. Orca credentials are separate.

## Clear local data

Sign out first. Switch away from the target slot, stop Claude tasks and close the client. Select another managed account before removing one from Orca. Check private folders for projects and back up anything you want to keep. Under Manage, preview the folders to clear. Removing the managed account also erases its Orca credentials. After two confirmations, private snapshots, chats, CLI settings and plugins may be permanently lost. Cloud accounts remain intact.

Snapshots can contain sessions. Shared ~/.claude and ~/.claude.json, Keychain entries, external tools and exported backups are not directly erased. Orca cannot remove the system identity. Running processes, ownership conflicts, repository markers, links or changes since preview block cleanup. Removal across apps cannot be rolled back atomically. Refresh both inventories after interruption and verify what remains before retrying. Investigate stale locks or staged snapshots before proceeding.

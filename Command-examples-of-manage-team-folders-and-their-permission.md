Command examples of manage team folders and their permission

Below two command will add members, or delete members from team folders and their subfolders.
* [teamfolder member add](https://github.com/watermint/toolbox/blob/master/doc/generated/teamfolder-member-add.md)
* [teamfolder member delete](https://github.com/watermint/toolbox/blob/master/doc/generated/teamfolder-member-delete.md)

If you wanted to know who can access to team folders, please use the command below.
* [teamfolder member list](https://github.com/watermint/toolbox/blob/master/doc/generated/teamfolder-member-list.md)
* [team content member list](https://github.com/watermint/toolbox/blob/master/doc/generated/team-content-member-list.md)

The command `teamfolder member list` is designed only for team folders. 
If you wanted to include shared folders in the team, please use the command `team content member list`.

# Adding members to team folders

For the command `teamfolder member add`, the command will create team folders if the team folder does not exist for the name in the team.
For example, if you run the command with the below data, the command will do the following:

Data file:
```
Sales,,editor,Tokyo Sales Team
Sales,,editor,Sydney Sales Team
Sales,Account,editor,Deal Support Team
Sales,Report,viewer,alex@example.com
Sales,Report/Monthly,viewer,kevin@example.com
HR,,editor,HR Team
HR,Hiring,editor,Directors
HR,Hiring/Interview,viewer,Interview Moderators
```

Command will do:
1. Create the team folder "Sales" if that does not exist.
2. Add the group "Tokyo Sales Team" as editor of the team folder "Sales".
3. Add the group "Sydney Sales Team" as editor of the team folder "Sales".
4. Add the member `alex@example.com` as a viewer of the folder "Sales/Report".
5. Add the member `kevin@example.com` as a viewer of the folder "Sales/Report/Monthly".
6. Create the team folder "HR" if that does not exist.
7. Add the group "HR Team" as editor of the team folder "HR".
8. Add the group "Directors" as editor of the team folder "HR/Hiring".
9. Add the group "Interview Moderators" as a viewer of the team folder "HR/Hiring/Interview".

Note: the command will not create a group if a group not found in the team for the name.

Please see more detail on [the command manual](https://github.com/watermint/toolbox/blob/master/doc/generated/teamfolder-member-add.md).

# Deleting members from team folders

The command `teamfolder member delete` will remove the members from the folder. However, the command does nothing if the member does not have access to the folder at that time.
For example, if you run the command with the below data, the command will do the following:

Data file:
```
Sales,,editor,Tokyo Sales Team
Sales,Report,viewer,alex@example.com
```

Command will do:
1. Delete the "Tokyo Sales Team" from the team folder "Sales".
2. Delete the member `alex@example.com` from the folder "Sales/Report".

Please see more detail on [the command manual](https://github.com/watermint/toolbox/blob/master/doc/generated/teamfolder-member-delete.md).

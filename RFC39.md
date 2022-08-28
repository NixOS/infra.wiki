The sync tool runs on eris, and pushes to https://github.com/NixOS/rfc39-record/blob/main/invitations.

If someone lost their invitation:

1. stop the sync timer: `systemctl stop rfc39-sync.timer`
1. wait for any ekxisting rfc39-sync jobs to completely finish
1. find the user's ID via `https://api.github.com/users/USERNAME`
1. make sure https://github.com/NixOS/rfc39-record/blob/main/invitations contains that ID already.
   If it doesn't, they weren't invited.
   This may be a scam.
1. edit the invitations file and remove their user ID, commit, and push to main
1. start the sync timer

The user should have a fresh invite on the next run.
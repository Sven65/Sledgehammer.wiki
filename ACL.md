# ACL Roadmap
- Perms for everyone
- Perms per role
- Commands

# Permission nodes

- Messages
  - `messages.*`
    - Grants all permissions in the message node
  - Blacklist
    - `messages.blacklist.ignored`
      - Users with this permission is ignored from the blacklist
    - `messages.blacklist.manage`
      - Users with this permission can manage the blacklist, such as add and remove from it.
    - `messages.blacklist.*`
      - Grants access to all permissions under `messages.blacklist`
  - Links
    - `messages.links.embed`
      - Allows the user to post links
    - `messages.links.invite`
      - Allows the user to post invite links
    - `messages.links.*`
      - Grants access to all permissions under `messages.links`
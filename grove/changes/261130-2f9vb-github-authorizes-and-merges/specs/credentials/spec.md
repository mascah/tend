# Changes to credentials

The changes that change 261130-2f9vb proposes to the requirements of
`credentials`, a new capability: no maintained spec at 88f3c73. This is
future work: nothing here describes the target branch until the change is
implemented and the maintained spec is written.

The publishing account is the one the publication spec names. An account
administers a repository when GitHub gives it the permission `admin`
there, which lets it bypass the target's rules. Any other account with
write access can approve the publishing account's pull request.

## ADDED Requirements

### Requirement: Watch refuses a runner that holds another account's token

When `tend watch` starts with a repository whose origin is listed for
publishing, and `gh` on the runner holds a token of any account but the
publishing one, or the publishing account administers that repository, the
system shall start nothing, say which account and why, and exit 3.

#### Scenario: The owner signed in beside the bot

- GIVEN `gh` holds a token for `the-bot`, which has write access, and one
  for `owner`, which administers the repository
- WHEN `tend watch <repo>` starts
- THEN tend exits 3 naming `owner`, and starts no agent and no pass

#### Scenario: A teammate signed in beside the bot

- GIVEN `gh` holds a token for `the-bot` and one for `mate`, which has
  write access and could approve a pull request
- WHEN `tend watch <repo>` starts
- THEN tend exits 3 naming `mate`

#### Scenario: The bot alone

- GIVEN `gh` holds a token for `the-bot`, which has write access, and for
  no other account
- WHEN `tend watch <repo>` starts
- THEN its passes run

#### Scenario: The bot administers the repository

- GIVEN `gh` holds only `the-bot`'s token, and `the-bot` administers the
  repository
- WHEN `tend watch <repo>` starts
- THEN tend exits 3 saying `the-bot` administers the repository

#### Scenario: An origin not listed

- GIVEN a repository whose origin is not listed in `TEND_STATE/publish`,
  and `gh` holds the owner's token
- WHEN `tend watch <repo>` starts
- THEN its passes run, as tend publishes and merges nothing there

#### Scenario: A person at the terminal

- GIVEN `gh` holds the owner's token beside the bot's
- WHEN the owner runs `tend <repo> <item>`
- THEN tend runs the attempt as before


## Observed current behavior

Evidence, not agreement, from tend at 88f3c73:

- `watch.go`, `preflight`: `tend watch` refuses to start when `gh` holds no
  token for the publishing account, when that token has the `workflow`
  scope, or when the account cannot push to the origin. It reads no other
  account's token, and the permission `ADMIN` passes.
- `guide/setup.md`, section 4, and `README.md` tell the owner to sign the
  bot in to `gh` beside their own account.

# Contributing to Awesome Blood

Thanks for taking the time. This list is small on purpose and strict about what goes in it, because a list that accepts everything stops being useful.

## What an entry needs

- **A real project**, in public, with a link that resolves. A repository is ideal; a project page is fine if the code lives somewhere linked from it.
- **The project's own address.** A submitted link may carry tracking parameters as long as they only identify this list as the source; otherwise the link is the project's own address.
- **Written in Blood, or built for it.** Either the program itself is Blood code, or a Blood engine under a thin harness in another language, or a tool that works on Blood code without being written in it. The two categories are set out below.
- **One line that says what it does**, in plain words, ending with a full stop. No marketing, no superlatives, no emoji, no star counts, no "blazingly fast".
- **Honesty about lineage.** If it is a port, a rewrite, or a wrapper around an existing project, the description says which one. "X rebuilt in Blood" is a good description. "X" when it is not X is not.

## The two categories

The list keeps two different claims apart, and an entry has to be one of them.

**Written in Blood.** The program itself is Blood code. The repository has to contain `.blood` source: a repository with no `.blood` file in it is not a Blood program, however it describes itself, and GitHub's language label proves nothing either way. A Blood engine under a thin harness in another language counts, and the description says so when the Blood part is small. These entries fill the application sections, from Browsers and rendering down.

**Built for Blood.** A tool that works on Blood code without being written in it: a planner, verifier, generator, editor, agent or similar. These go in **Tooling built for Blood**, and the description has to say what the tool is written in. None of them is described as a Blood program.

One stated exception: **The language and toolchain** section is the language's own machinery, such as compilers, grammars, package managers and builders. Those are judged by what they do for Blood and are not asked to contain Blood source, because a grammar or a package manager for a language is not usually written in it.

## Order and format

Entries are a single line, in the form:

```
- [Name](https://example.com) - What it does, in one sentence.
```

Names are alphabetical inside their section, and a project appears once. Names sort as slugs: case folded, with a space and a hyphen treated as the same separator, which sorts before letters. So `Blood Office` sorts as `blood-office` and comes before `Bloodcast`, and `Blood Trail` sorts as `blood-trail` and comes before `bloodfetch`.

If a name is already taken by another project in the list, disambiguate it in the name rather than in the description.

## Sending a change

1. Open a pull request that edits `README.md`. One entry or one section per pull request keeps review quick. The template asks for the link, the category and the sentence, which is also what the checks look for.
2. Put the project in the section where a reader would look for it, not where its repository happens to live.
3. Say in the pull request what the project is built with, if that is not obvious from its repository.

Everyone whose pull request is merged is named in the Contributors section of `README.md`.

A suggestion sent as an issue is just as welcome as a pull request. There are templates for a project and for a link that has died.

## What the checks enforce

Every pull request runs the same checks, and the weekly run does the same over the whole list. Each failure names the README line and what to change.

- **One line per entry.** A wrapped description or a stray line in a section fails, because the parser and a reader both read it as a broken entry.
- **A full stop** at the end of every description.
- **Alphabetical inside the section**, by the slug rule above.
- **No duplicate project.** Two entries pointing at the same repository fail, even under different names.
- **Sections and Contents agree.** A section with entries has to be in the Contents, and every Contents link has to reach a real heading.
- **The category is stated.** An entry in Tooling built for Blood has to say what it is written in.
- **The repository exists.** A link that 404s, or a repository that has been deleted or made private, fails.
- **The repository is alive.** An archived repository fails, and so does one with no commits in the last year.
- **Blood source is real.** An entry outside Tooling built for Blood and The language and toolchain fails if its repository has no `.blood` file in it.
- **The link answers.** Every link is fetched with a timeout and a size cap, and the answer is classified: a 404 or a domain that no longer resolves is dead and fails; a redirect to a sign-in page fails; a 403, a 429 or a server error is the site declining to talk to a robot and is reported without failing, because a reader's browser may be fine.

On a pull request, only the entries the pull request adds are checked against the network, so a contribution is never blocked by a link it did not touch. The weekly run checks everything.

## What a person decides

Some of the rules cannot be checked by a script, and pretending otherwise would be worse than saying so:

- Whether a project is real rather than a demo, a mock-up or an empty repository.
- Whether the one sentence is accurate, and whether a port or a wrapper is described honestly.
- Whether an archived project is still worth reading, which decides between removing it and keeping it marked archived.
- Whether a link that answers with a 403 is alive for a reader or genuinely gone.

Those are the maintainer's call on review. The checks are there to catch what a script can see, not to replace the reading.

## What gets removed

- A link that stops resolving.
- A repository that is deleted or archived, unless it is still worth reading, in which case it is marked archived.
- A project with no commits for a year.
- An entry whose description no longer matches what the project does.

The last two are detected by the weekly check, which names the repository and how long it has been silent. Removing it, or keeping it with an archived mark, is a person's decision, taken on the issue the check opens.

If you spot any of these before the check does, an issue is as welcome as a pull request.

## The list itself

The content of this list is released under CC0. By contributing you agree to release your contribution under the same terms.


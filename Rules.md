TODO< link to wiki of 19NAR2 because the same rules are also implemented here >

# procedural
## neg ded
`a =/> --b.`<br />
`b!`<br />
|-<br />
`--a.`

justification: We need a way to propagate neg-goals so that the agent avoids these situations.<br />
example: if we have `X =/> --alive.` and goal is `alive! :|:` then we shouldn't do `X`<br />
implementation status: implemented in master<br />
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

## revision
**case pos+pos or neg+neg**<br />
`a =/> b.`<br />
`a =/> b.`<br />
|-<br />
`a =/> b.`<br />

`a =|> b.`<br />
`a =|> b.`<br />
|-<br />
`a =|> b.`<br />
(=|> is currently not implemented)

**case neg+pos**<br />
`a =/> b.`<br />
`--(a =/> b).`<br />
|-<br />
`a =/> b.`<br />
justification:neg goals need to be handled specificially because exp() of the sentence will be to low for the task to get selected. so we just flip it with `--` negation<br />
implemented: this case isn't currently implemented<br />
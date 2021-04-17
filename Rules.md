Rules from 19NAR2 are all implemented [[19NAR2 wiki]](https://github.com/PtrMan/19NAR2/wiki/NAL-Rules)

# procedural
## ded
This is a revised ded function different than the one used in Pei's theory. Reason is, because the derived goal isn't valid without the condition, see [[memo]](https://gist.github.com/PtrMan/dc47200d4d7be18b0ed63705c3575d29)<br /><br />
`a =/> b.`<br />
`b!`<br />
|-ded if freq of =/> is > 0.5 <br />
`a!`
<br /><br />
`a =/> b.`<br />
`--b!`<br />
|-ded if freq of =/> is > 0.5 <br />
`--a!`

## neg ded
`a =/> --b.`<br />
`b!`<br />
|-ded **if freq of =/> is > 0.5** <br />
`--a!`
justification: We need a way to propagate neg-goals so that the agent avoids these situations.<br />
example: if we have `X =/> --alive.` and goal is `alive! :|:` then we shouldn't do `X`<br />
implementation status: implemented in master<br />
<br />
`a =/> b`.<br />
`--b`!<br />
|-ded if freq of =/> is > 0.5 <br />
`--a!`<br />
justification: "if a follows from b and we don't want b then we don't want a"     We need to propagate neg goals<br />
implementation status: not yet implemented<br />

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
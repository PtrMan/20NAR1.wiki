# IMPORTANT
rules are unnecessary, because NAL theory covers all cases.
# RULES

Rules from 19NAR2 need to be modified [[19NAR2 wiki]](https://github.com/PtrMan/19NAR2/wiki/NAL-Rules)


# causality
<br />
`a =C/> b`.<br />
`b`!<br />
|- f_missing=(1-(1-f1)*f2, (1-f1)*f2*c1*c2)        if b.freq < 0.5 f_missing else f_ded<br />
`a!`<br />
<br /><br />
`a =C/> --b`.<br />
`--b`!<br />
|- f_missing=(1-(1-f1)*f2, (1-f1)*f2*c1*c2)        if b.freq < 0.5 f_missing else f_ded<br />
`a!`<br />
<br /><br />

## procedural

### neg ded
`a =C/> --b.`<br />
`b!`<br />
|-ded **if freq of =/> is > 0.5** <br />
`--a!`<br />
justification: We need a way to propagate neg-goals so that the agent avoids these situations.<br />
example: if we have `X =/> --alive.` and goal is `alive! :|:` then we shouldn't do `X`<br />
implementation status: implemented in master<br /><br />
a =C/> b.<br />
--b!<br />
|-ded if freq of =/> is > 0.5<br />
--a!<br />
justification: "if a follows from b and we don't want b then we don't want a" We need to propagate neg goals<br />
implementation status: not yet implemented<br /><br />



## revision
**case pos+pos or neg+neg**<br />
`a =C/> b.`<br />
`a =C/> b.`<br />
|-<br />
`a =C/> b.`<br />

`a =C|> b.`<br />
`a =C|> b.`<br />
|-<br />
`a =C|> b.`<br />
(=C|> is currently not implemented)

**case neg+pos**<br />
`a =C/> b.`<br />
`--(a =C/> b).`<br />
|-<br />
`a =C/> b.`<br />
justification:neg goals need to be handled specificially because exp() of the sentence will be to low for the task to get selected. so we just flip it with `--` negation<br />
implemented: this case isn't currently implemented<br />
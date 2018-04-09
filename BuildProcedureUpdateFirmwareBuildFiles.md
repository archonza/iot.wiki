In /user/import.mk replace the following:

`ifdef APP`
`USRSRC := applications/$(APP)`
`endif`

With:

`ifdef APP`
`USRSRC := ../../../iot/app/$(APP)`
`endif`

And:

`ifdef TEST`
`USRSRC := tests/$(TEST)`
`endif`

With:

`ifdef TEST`
`USRSRC := ../../../iot/test/$(APP)`
`endif`
### In /user/import.mk replace the following:

`ifdef APP`<br/>
`USRSRC := applications/$(APP)`<br/>
`endif`

### With:

`ifdef APP`<br/>
`USRSRC := ../../../iot/app/$(APP)`<br/>
`endif`

### And:

`ifdef TEST`<br/>
`USRSRC := tests/$(TEST)`<br/>
`endif`

### With:

`ifdef TEST`<br/>
`USRSRC := ../../../iot/test/$(APP)`<br/>
`endif`
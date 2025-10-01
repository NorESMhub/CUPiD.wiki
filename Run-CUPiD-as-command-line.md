On the `ipcc` node, CUPiD is installed at: `/diagnostics/CUPiD-src`

A wrapper script `cupid_run.sh` is created to mimic the well-known `diag_run`, with similar input arguments.

For example,
```bash
# to invoke atm, ice, and rof diagnostics
/diagnostics/CUPiD-src/helper_scripts/cupid_run.sh -m atm,ice,rof \
-c1 n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.oldcamnl.202509012 -s1 0001-01-01 -n1 30 \
-c2 n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.oldclminit.202509012 -s2 0001-01-01 -n2 20 \
-i1 /nird/datalake/NS9560K/noresm3/cases -i2 /nird/datalake/NS9560K/noresm3/cases
```

```bash
# to invoke lnd diagnostics
/diagnostics/CUPiD-src/helper_scripts/cupid_run.sh -m lnd \
-c1 n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.oldcamnl.202509012 -s1 0001-01-01 -n1 30 \
-c2 n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.oldclminit.202509012 -s2 0001-01-01 -n2 20 \
-i1 /nird/datalake/NS9560K/noresm3/cases -i2 /nird/datalake/NS9560K/noresm3/cases
```

Note, the land diagnostics may not work due to unsupported grid/SE configurations.

The outcome webpage will be generated under:
[https://ns2345k.web.sigma2.no/datalake/diagnostics/CUPiD](https://ns2345k.web.sigma2.no/datalake/diagnostics/CUPiD)

Sample output, click [here](https://ns2345k.web.sigma2.no/datalake/diagnostics/CUPiD/yanchun/)

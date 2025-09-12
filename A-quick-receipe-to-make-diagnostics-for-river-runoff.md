## Preparation
Prepare folders and files
```bash
$ mkdir -p ~/diagnostics/CUPid-src/examples/key_metrics
$ cd ~/diagnostics/CUPid-src/examples/key_metrics
$ case_name=n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.20250829
$ cp /diagnostics/CUPiD-src/examples/key_metrics/config.yml config_${case_name}.yml
```

## Configuration
Make changes in the config_${case_name}.yml:
```yaml
global_params:
  case_name: 'n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.20250829'
  base_case_name: null
  CESM_output_dir: '/nird/datalake/NS9560K/noresm3/cases'
  start_date: '0001-01-01'
  end_date: '0050-01-01'
  base_start_date: null
  base_end_date: null
```

## Run CUPiD diagnostics
Activate CUPiD conda environment and run the diagnostics
```bash
$ conda activate /diagnostics/CUPiD-env/cupid-infrastructure
$ cupid-diagnostics -rof ./config_${case_name}.yml
```

## Make webpage
Create python notebook (webpage)
```bash
$ cupid-webpage ./config_${case_name}.yml
$ html_root=/nird/datalake/NS2345K/www/diagnostics/CUPiD/$USER/
$ mkdir -p $html_root
$ mv _build $html_root/$case_name
```

## Browse the results
You should be able to find the web interface at:

https://ns2345k.web.sigma2.no/datalake/diagnostics/CUPiD/$USER/n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.20250829/html/rof/global_discharge_ocean_compare_obs.html

This is [my example.](https://ns2345k.web.sigma2.no/datalake/diagnostics/CUPiD/yanchun/n1850.ne16_tn14.noresm3_0_beta02-run2_yr001.20250829/html/rof/global_discharge_ocean_compare_obs.html)



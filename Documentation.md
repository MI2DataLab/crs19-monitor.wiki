## Python requirements
 
```
conda env update --file enviroment.yml
conda activate crs19
pip install -r requirements.txt
```

## File structure
```
/some/path/ - directory for this pipeline
/some/path/repo/ - this repo should be there
/some/path/data/ - dir for all data produced and used by pipeline (see initialize data for first run)
/some/path/tmp/ - dir for temporary files and logs
/some/path/site_dist/ - directory for built reports
/some/path/backup/ - backups of data and site_dist
```

## Config

Copy file scripts/config.example.py to scripts/config.py and configure credentials and region.

## Initialize data

**data/clade_config.tsv**
```
clade   color   is_alarm        name
20A.EU2 #E9C622 0
19A     #51A4B8 0
20D     #E5BC13 0
19B     #67AFBF 0
20C     #E1B103 0
20E (EU1)       #82B8B6 0
20G     #E58600 0
20A     #ACC07E 0
20B     #3B9AB2 0
20J/501Y.V3     #7F00FF 1       gamma
20H/501Y.V2     #EB5000 1       beta
20I/501Y.V1     #F21A00 1       alpha
20B/S.484K              1
20C/S.452R              1
20C/S.484K              1
20A/S.484K              1
20A/S.154K              1
20A/S.478K              1
```

**data/pango_config.yml**
```
color:
name:
alarm: false
sub:
  - id: B
    sub:
      - id: 1
        sub:
          - id: 1
            sub:
              - id: 7
                name: alpha
                color: '#F21A00'
                alarm: true
          - id: 351
            name: beta
            alarm: true
          - id: 427
            alarm: true
            name: epsilon
          - id: 429
            alarm: true
            name: epsilon
          - id: 525
            alarm: true
            name: eta
          - id: 526
            alarm: true
            name: iota
          - id: 617
            alarm: true
            sub:
              - id: 1
                name: kappa
              - id: 2
                name: delta
  - id: P
    sub:
      - id: 1
        alarm: true
        name: gamma
      - id: 2
        alarm: true
        name: zeta
      - id: 3
        name: theta
```

**Update nextclade config**
```
UPDATE_REFERENCE=1 python repo/scripts/task_fasta_to_clades.py
```
## Schema

<p align="center">
<img width=800 src="https://github.com/MI2DataLab/crs19-monitor/blob/main/doc/schema.png">
</p>

# Downloading SRA data
First we downloaded the accession list of SRA files from SRA database url provided under additional information in the paper. The file was saved in Raw-Data directory as SraAccList.txt
## Setup
```conda install -c bioconda/label/cf201901 sra-tools```
## Bash Script called Download-Sra.sh
```
for file in $(cat ../Raw-Data/SraAccList.txt)
do
prefetch $file
done
```

### Output
```
└── public
    └── sra
        ├── SRR12245789.sra  
        ├── SRR12245790.sra
        ├── SRR12245791.sra
        ├── SRR12245792.sra
        ├── SRR12245793.sra
        ├── SRR12245794.sra
        ├── SRR12245795.sra
        ├── SRR12245796.sra
        ├── SRR12245797.sra
        ├── SRR12245798.sra
        ├── SRR12245799.sra
        └── SRX6727228.sra.cache
```




## Run EmbedTAD
### Parameters
* -i or --input: nXn matrix file (Required). 
* -r or --resolution: resolution of the nXn matrix such as 5000 for 5Kb, 10000 for 10Kb (Required).
* -o or --output: output file name without extension (Required).
* -w or --worker: which version you want to use (Optional). Available options: CPU, GPU. Default: GPU
* -n or --normalization: if you want to normalize your input matrix with Gaussian Filter (Optional). Available options: True, False. Default: True
* -h or --help: print the available parameters.

```
python3 embedtad.py --input input_matrix.txt --output output --resolution 10000 --worker GPU --normalization True
```

### Example with our provided data:
1. Unzip example data
```
cd test
unzip gm12878_10k_chr21.txt.zip
cd ..
```
2. Run GPU or CPU implementation
    * GPU
        ```
        python3 embedtad.py --input ./test/gm12878_combined_10000_chr21.txt --output ./test/embedtad_gm12878_combined_10000_chr21 --resolution 10000 --worker GPU --normalization True
        ```
    * CPU
        ```
        python3 embedtad.py --input ./test/gm12878_combined_10000_chr21.txt --output ./test/embedtad_gm12878_combined_10000_chr21 --resolution 10000 --worker CPU --normalization True
        ```
3. Observe results
```
cd test
```


## Output
* <*>.bed (BED-like) file contains TAD regions as follows-

| Start (bin) | Start | End (bin) | End | Count (bin) |
|-------|-------------|-----|-----------|------------|
| 945   | 9440000     | 955 | 9550000   | 11         |
| 968   | 9670000     | 983 | 9830000   | 16         |
| 988   | 9870000     | 1007| 10070000  | 20         |
| 1011  | 10100000    | 1069| 10690000  | 59         |
| 1084  | 10830000    | 1101| 11010000  | 18         |
| 1121  | 11200000    | 1434| 14340000  | 314        |
| 1436  | 14350000    | 1520| 15200000  | 85         |
| 1521  | 15200000    | 1530| 15300000  | 10         |
| 1531  | 15300000    | 1541| 15410000  | 11         |
| 1542  | 15410000    | 1552| 15520000  | 11         |

* <*>_tq.txt file contains TAD Quality score.
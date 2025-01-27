# Run EmbedTAD
## Parameters
* -i or --input: nXn matrix file (Required). 
* -r or --resolution: resolution of the nXn matrix such as 5000 for 5Kb, 10000 for 10Kb (Required).
* -o or --output: output file name without extension (Required).
* -w or --worker: which version you want to use (Optional). Available options: CPU, GPU. Default: GPU
* -n or --normalization: if you want to normalize your input matrix with Gaussian Filter (Optional). Available options: True, False. Default: True
* -h or --help: print the available parameters.

```
python3 embedtad.py --input input_matrix.txt --output output --resolution 10000 --worker GPU --normalization True
```

## Example with our provided data:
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
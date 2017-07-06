#many .doc to 1 .txt


unoconv -f txt *.doc

tail -f *.txt > merge.txt

cat fichero_1.txt fichero2.txt > fichero_combinado.txt

sed '/CONTROL DE CAMBIOS DEL DOCUMENTO/,/Ph-/d' file2.txt >file3



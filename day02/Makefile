build: day02.HAL
	HALSFC day02.HAL

run: build
	cat input.txt | sed -e "s/./&\n/g" | yaHALMAT2 halmat.bin

test: build
	cat test.txt | sed -e "s/./&\n/g" | yaHALMAT2 halmat.bin
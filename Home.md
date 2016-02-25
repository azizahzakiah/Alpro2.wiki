``# Arsip sequential

***

Arsip sequential adalah sekumpulan rekaman yang disimpan dalam media penyimpanan sekunder komputer, yang dapat diakses secara berurutan mulai dari rekaman pertama sampai dengan rekaman yang terakhir, rekaman per rekaman secara searah. 
Rekaman terakhir adalah rekaman fiktif, yang menandai akhir dari arsip yang disebut sebagai EOF (End Of File).
Setiap rekaman boleh berisi type dasar ataupun type terstruktur yang telah didefinisikan. Setiap rekaman strukturnya sama. Elemen dari rekaman disebut sebagai Field. Ada field atau sekumpulan field rekaman yang karena kekhususannya dalam proses disebut sebagai Key. Jika key dari setiap rekaman tidak ada yang sama (unik), maka key menjadi identitas rekaman yang disebut sebagai Primary Key.
Setiap rekaman dapat diakses dan dibaca menurut urutannya <br>
`#include <stdio.h>`<br>
`#include <stdlib.h> //untuk menggunakan fungsi exit()`<br>
`int main()` <br>
`{`<br>
`FILE *PointerFile;` <br>	
	`//Input data karakter ke dalam file` <br>
	`PointerFile = fopen("Coba1a.TXT","at");`<br>
	`fputc('A',PointerFile);`<br>
	`fputc('I',PointerFile);`<br>
	`fputc('U',PointerFile);`<br>
	`fputc('E',PointerFile);`<br>
	`fputc('O',PointerFile);`<br>
	`fclose(PointerFile);`<br>
`}`<br>
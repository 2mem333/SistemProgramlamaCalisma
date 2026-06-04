echo bu bir yazidir > deneme.txt   #terminale değil dosyaya yönlendirme yapar
echo * > out.txt
echo "*" > out.txt
echo "ekleme" >> out.txt #mevcut dosyaya ekleme yapar
echo -n deneme ##-n parametresi yazdirdiktan sonra yeni satir koymaz


cat < out.txt #out.txt dosyasinin icerigini stdout'a aktarir

cat > out.txt #bu sefer stdout out.txt dosyasina baglanir
#yani terminale girdigimiz veriler, out.txt'ye aktarilir.


#cat << exit  >> out.txt #exit keywordunu gorene kadar ekleme yapar


##--------------1. FD YÖNLENDİRME--------------------------------

#fd    kaynak
#0     <stdin(keyboard)
#1     >stdout(terminal)
#2     >stderr(terminal)

exec 3> out.txt #3 numarali fd'nin standart cikisini out.txt yap
echo "deneme yazisi" >&3  #out.txt icine yazar

cat <&3  #hata verir cunku fd'nin girisini belirlemedik
exec 3<> out.txt
cat <&3 #şimdi başarıyla çalışır

exec 3>&-  #fd'yi serbest birakir

##--------------2. WC KULLANIMI--------------------------------
 
echo "efe sevinc" | wc   # 1   2   11
#önce line sayısı, sonra kelime sayisi, sonra karakter sayisi gosterir

#wc -c   sadece karakter
#wc -w   sadece kelime 
#wc -l   sadece satir sayisi gosterir


##--------------3. CUT KULLANIMI--------------------------------

echo "abcdef" > cut -c1-3  #abc  
#birinci karakterden 3. karaktere kadar alir
#burada ilk karakterin indeksi 1 oluyor.

echo "abcdef" | cut -c1,3,5 #ace
#1. 2. 5. karakterleri alir


##--------------4. SORT KULLANIMI--------------------------------
sort out.txt #satirlari alfabetik sekilde siralar
sort +4n out.txt #eski unix dizimi, 4. sutuna gore sayisal sirala


##--------------5. HEAD/TAIL KULLANIMI--------------------------------
head -3 out.txt #dosyanin ilk 3 satirini gosterir
tail -3 out.txt #dosyanin son 3 satirini gosterir
#her ikisi de parametresiz kullanilirsa default 10 satir gosterir


##--------------5. CMP KULLANIMI--------------------------------
cmp out.txt out2.txt #out.txt out2.txt differ: char 1, line 1
#iki dosyada ilk farkli gordugu satiri ekrana yazdirir.

##--------------5. DİFF KULLANIMI--------------------------------
diff out.txt out2.txt #eger hic cikti yoksa iki dosya ayni

##--------------5. EKSTRA ŞEYLER--------------------------------
od out.txt #dosya icerigini byte byte gosterir octal

uniq -u out.txt
uniq out.txt # ardisik olarak tekrar eden satirlari kaldirir
sort out.txt | uniq #kopya satirlari siler mesela
nohup komut #terminal kapansa bile komut calismaya devam eder

##--------------TEE KULLANIMI--------------------------------
echo "selam bebis" |tee output.txt #hem ciktiyi ekrana basar hem dosyaya yazar
echo "selam bebis" |tee output.txt > /dev/null #artik erkana basmaz ciktiyi

##--------------EXTENDED GREP EGREP--------------------------------
egrep "pattern" out.txt #eslesen patternler varsa onlari ekrana yazdirir
egrep -i #büyük küçük harf duyarsiz
egrep -n #satir numaralarini gosterir
egrep -c #pattern iceren satirlarin sayisini verir

egrep -c ".*" out.txt #mesela bu toplam satir sayisini verio

a.c = abc, agc, a4c   herhangi bir karakter gelebilir
ab*c = karakter istedigi kadar tekrar edebilir 0->sonsuz
ab+c = ac, abc  karakter en az 1 defa tekrar edicek
ab?c = karakter olabilir de olmayabilir de. en fazla 1 defa tekrar edicek
(abc|bca) = ya abc ya bca olacak
^pattern = eslemeye satir basindan baslar
pattern$ = eslemeye satir sonundan baslar
[^e] = e dışında tüm karakterler
abc{3} = c 3 defa tekrar edecek 


#içerisinde sadece bir tane e karakteri içeren satırları bul
egrep "^[^e]*e[^e]*$" out.txt


##--------------COMMAND SUBSTITION--------------------------------
output=$(ls) #$() işleci, ls komutunu çalıştırır ve çıktısını döndürür
output=`ls` #ayni işlev

##--------------INTEGER ARITHMATICS--------------------------------
a=3
b=4

((a++)) #aritmatik ifade çalıştırılırken böyle iki parantez kullaniyoruz
sum=$((a+b)) #command substution ile sum degiskenine atiyoruz degeri, ancak burada 3 defa ( kullanmiyoruz

echo $sum #8

##--------------STRING MANIPULATION--------------------------------
str="abcdefg"
echo ${str:1} #1. indeksten basla tum karakterieri al
#NOT 0. indeks de var burada

echo ${str:1:3} #1. indeksten basla toplam 3 karakter alcan
echo ${str:(-2)} #sondan 2 karakter oku
echo ${#str} #toplam karakter uzunlugunu goster

echo ${str:${#str}-1}
a=1
echo ${str:$a}

##--------------PATTERN SILME--------------------------------
file="bruh/home/efe"
filename=${file#*/}  baştan itibaren ilk eşleşen yeri siler
filename=${file##*/} baştan itibaren son eşleşen yer kadar siler

eğer # yerine % kullanılırsa bu sefer sonran itibaren silmelere başlar


##--------------ARRAYS--------------------------------
dizi=(1 2 3) bu şekilde oluşturulur
echo ${dizi[0]} bu şekilde erişilir

echo ${dizi[*]}  tüm elemanlari yazdirir
echo ${#dizi[*]} dizinin boyutunu yazdirir

##--------------ALT PROCESSLERDE KOMUT-------------------
(cd .. ; ls) #(cmd1) ile bir alt process açarız ve komutu orda çalıştırırz.

x=10
(x=0) #alt process, x'in kopyasi uzerinde islem yapar
echo $x #x hala 10 olarak kalir


##--------------RETURN VALUES-------------------
echo $? #en son calisan programin geriye dondurdugu deger
echo $! #en son calisan processin pid'i
echo $$ #shellin süreç id'si
$@ argümanlar dizisi
$* argümanlar string dizisi
$# argüman sayisi
shift #argümanları bir sola kaydirir {$10} -> {$9} olur

##--------------KULLANICIDAN GİRİŞ ALMA-------------------
read x y #okunan satirin ilk kelimesi x, geri kalani y olur
read x y z #ilk kelime x, ikinci kelime y geri kalan z olur

##--------------SHELL SCRIPTING-----------------

#-REKURSİF SCRİPT-
echo $1
$0 $(($1+1))
#-----------------


#--------------AND OR OPERATORS------------
cmd1 && cmd2 #eger cmd1 true donerse, cmd2 calistirilir

cmd1 || cmd2 #eger cmd1 true donerse calisma durdurulur


#------------CONDITIONAL STATEMENTS-------------
(($a==10)) veya [$a -eq 10] #tam sayi koşul ifadesi yazılır
[[ $var = "efe" ]] #string koşul ifadesi

[ $a -eq 10 ] ==
[ $a -ne 10 ] !=
[ $a -gt 10 ] >
[ $a -lt 10 ] < 
[ $a -qe 10 ] <=
[ $a -le 10 ] >=

YA DA TÜM BUNLAR YERİNE DİREKT

(($a == $b)) kullan SADECE İNTEGER İÇİN, STRİNG YAPACAKSAN [[ ]]

#------------IF STATEMENTS-------------
if [$a -eq $b]
   then commands
   else commands
fi

if [$a -eq $b]; then commands; else commands; fi

#------------FOR LOOPS-------------
for i in {1..3}
do echo $i
done

#veya direkt c++ sözdizim ile kurduk
for ((i=0; i<5; i++))
do
    echo "$i"
done

#------------WHILE LOOPS-------------
while command-list #en son komutun true ise doner
do
   commands
done

#------------READING FILES-------------
while read LINE #dosyanin her satirini tek tek alir
do ...
done < file #dosyayi giris olarak verdik


head -3 out5.txt | tail -1 | (read a; echo ${a:0:1})


**Checking the existence of a folder (Проверка существования директории):**
``` bash
if ! [ -d /path/directory/ ]; then
echo 'No directory'
fi
```
**Checking the existence of a file (Проверка существования файла):**
``` bash
if ! [ -f /path/to/file ]; then
echo 'No file'
fi
```
**Delete the first line from the file (Удалить первую строку из файла и сохранить файл):**
``` bash
sed -i '1d' filename
```
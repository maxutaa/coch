# coch

Модная молодежная надпись **КОЧ** прямо у вас в терминале. 

Запускаешь — и она плавно ползет сверху вниз по строчкам. Выход — клавиша `q` или `Ctrl+C`.

## Установка

Скачай файл и сделай его исполняемым. Например, в папку `~/.local/bin`:

```bash
mkdir -p ~/.local/bin
curl -o ~/.local/bin/coch https://raw.githubusercontent.com/maxutaa/coch/main/coch
chmod +x ~/.local/bin/coch

Если папки ~/.local/bin нет в PATH, добавь её:

echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

 coch

запуск^

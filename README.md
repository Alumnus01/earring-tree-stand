# Подставка-дерево под серьги

3D-модель для печати на 3D-принтере.

**Размеры:** основание Ø100 мм, высота ≈ 128 мм.  
**Состояние:** watertight, готова к слайсеру.

## Скачать STL

Прямая загрузка больших бинарных файлов через API ограничена, поэтому STL лежит в виде base64.

1. Скачайте файл [`earring_tree.stl.b64`](earring_tree.stl.b64)
2. Декодируйте его в нормальный STL:

**Linux / macOS / WSL:**
```bash
base64 -d earring_tree.stl.b64 > earring_tree.stl
```

**Windows PowerShell:**
```powershell
[IO.File]::WriteAllBytes("earring_tree.stl", [Convert]::FromBase64String([IO.File]::ReadAllText("earring_tree.stl.b64")))
```

После этого файл готов к печати.

Если хочешь другую версию модели — напиши.

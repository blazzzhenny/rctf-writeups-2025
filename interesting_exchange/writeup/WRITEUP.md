# 1. Анализ таска
Учитывая что эта задача в разделе криптография, и нам даны несколько изображений - можно сделать вывод, что задача является из области визуальной криптографии.

Алгоритмов визуальной криптографии не так много, а самый известный из них - был предложен в 1994г. двумя людьми: Мони Наор и Ади Шамир. Алгоритм предполагает, что расшифровать такое изображение можно только имея все его части, при обладании в размере n - 1 расшифровка становится невозможной.

# 2. Дешифровка
В сети есть большое количество примеров для дешифрования частей изображения в одно. Для этого напишем скрипт на языке программирования Python:
```python
from PIL import Image
import numpy as np

infile = str(sys.argv[1])
file, e = os.path.splitext(infile)

def decryption(image1, image2) -> Image:
    image1 = Image.open(image1)
    image2 = Image.open(image2)

    width, height = image1.size
    merged = np.ndarray((height, width))
    array1, array2 = np.array(image1), np.array(image2)
    print(' ')
    print('Decrypting...')

    for x in range(height):
        for y in range(width):
            if array1[x, y] == 255 and array2[x, y] == 255:
                merged[x, y] = 255
            else:
                merged[x, y] = 0

    mrg = Image.fromarray(merged)
    print('Mode: ' + mrg.mode)
    print('Decrypted image size: {}'.format(image1.size))

    mrg = mrg.convert(mode='P', colors=256)
    mrg.save('decrypt-' + file + '.bmp')
    print('Mode: ' + mrg.mode)
    print('Decrypted image size: {}'.format(image1.size))
```

На выходе получаем изображение, содержащее в себе флаг:
```text
rctf{v1su4l_crypt0_1s_0ld_syst3m}
```
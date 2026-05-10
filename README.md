# ITD_fix

Гайд как выложить свой баннер в соцсети ИТД

1) подготовить png картинку разрешением 1920x663
2) открыть режим рисования баннера
3) открыть консоль браузера (f12 -> консоль)
4) выполнить скрипт

```
f=document.createElement('input');f.type='file';f.onchange=e=>{v=window.fetch;window.fetch=(...a)=>{if(a[0].includes('/upload')){d=new FormData();d.append('file',e.target.files[0]);a[1].body=d}return v(...a)};console.log('READY')};f.click()
```
5) Откроется выбор фотографии, нужно выбрать подготовленную
6) Нажать кнопку "Загрузить баннер"
7) Кайфовать

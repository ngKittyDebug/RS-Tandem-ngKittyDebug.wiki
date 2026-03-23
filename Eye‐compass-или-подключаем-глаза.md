##  Подключение директивы EyeCompass в Angular

###  Импорт директивы

В начале файла компонента, где хотите использовать глаза:
```ts
import { EyeCompassDirective } from '../путь/к/директиве';
```

---

###  Добавьте директиву в imports компонента
```ts
@Component({
  selector: 'имя-компонента',
  standalone: true,
  imports: [EyeCompassDirective],
  templateUrl: './шаблон.html',
  styleUrl: './стили.scss',
})
```

> Директива должна быть в `imports`.

---

##  Использование в HTML
###  Отметьте зрачки

Каждый зрачок должен иметь атрибут `appDataPupil`:
```html
<ellipse appDataPupil ... />
<path appDataPupil ... />
```

---

##  Вы можете добавить данный атрибут к любому элементу и он будет следить за курсором :)

---
## Пожалуйста, не переворачивайте свои SVG!
В макете в [фигме](https://www.figma.com/design/9dnTfy6UhYytkxXTwezLT0/ngKittyDebug?node-id=0-1&t=UYw5tgQYpQzXKX4B-0) уже есть отзеркаленные котики  
Но если вам нужен косоглазик- переворачивайте в коде :D 
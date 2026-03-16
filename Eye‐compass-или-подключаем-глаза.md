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

###  Использование в HTML

В SVG добавьте атрибут директивы:
```html
<svg appEyeCompass>
  ...
</svg>
```
---

###  Отметьте зрачки

Каждый зрачок должен иметь атрибут `data-pupil`:
```html
<ellipse data-pupil ... />
<path data-pupil ... />
```
> Работает для `<ellipse>` и `<path>`.

## Пожалуйста, не переворачивайте свои SVG!
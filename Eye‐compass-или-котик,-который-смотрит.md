## 🔹 Подключение директивы EyeCompass в Angular

### 1️⃣ Импорт директивы

В начале файла компонента, где хотите использовать глаза:
```ts
import { EyeCompassDirective } from '../путь/к/директиве';
```

---

### 2️⃣ Добавьте директиву в imports компонента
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

### 3️⃣ Использование в HTML

В SVG добавьте атрибут директивы:
```html
<svg appEyeCompass>
  ...
</svg>
```
---

### 4️⃣ Отметьте зрачки

Каждый зрачок должен иметь атрибут `data-pupil`:
```html
<ellipse data-pupil ... />
<path data-pupil ... />
```
> Работает для `<ellipse>` и `<path>`.
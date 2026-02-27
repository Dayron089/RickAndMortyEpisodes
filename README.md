# Rick and Morty Episodes App

**Студент:** Пелих Дмитрий Александрович

## Variant Code

**RAM-EP-MOD_E23_NEXT_PREV**

## API Endpoints

| Назначение | Endpoint |
|-----------|----------|
| Список эпизодов | `GET https://rickandmortyapi.com/api/episode?page=1` |
| Детали эпизода | `GET https://rickandmortyapi.com/api/episode/{id}` |

## Описание модификатора

**MOD_E23_NEXT_PREV** — В экране деталей (Detail) реализованы кнопки "Previous" и "Next", которые позволяют переключаться между эпизодами из текущего загруженного списка без создания новых экранов.

### Как работает:
1. При клике на эпизод в списке, в экран деталей передаётся ID выбранного эпизода и список всех ID эпизодов текущей страницы
2. ViewModel хранит текущий индекс в списке и загружает данные через отдельный API-запрос `/episode/{id}`
3. Кнопка "Next" — переход к следующему эпизоду (индекс + 1)
4. Кнопка "Previous" — переход к предыдущему эпизоду (индекс - 1)
5. Кнопки автоматически отключаются на краях списка
6. Отображается индикатор позиции (например, "3 / 20")

## Стек технологий

- **Язык:** Kotlin
- **UI:** Jetpack Compose (Material 3)
- **Навигация:** Jetpack Compose Navigation
- **Сеть:** Retrofit + OkHttp
- **DI:** Hilt
- **Асинхронность:** Kotlin Coroutines + StateFlow

## Архитектура

```
Data Layer (DTO) → Domain Model → Repository → ViewModel → Composable UI
```

- **DTO** (`EpisodeDto`, `InfoDto`, `EpisodeListResponseDto`) — точное отображение JSON-ответа API
- **Domain Model** (`Episode`) — UI-модель с маппингом из DTO (DTO не показывается в UI напрямую)
- **Repository** (`EpisodeRepository` / `EpisodeRepositoryImpl`) — абстракция доступа к данным
- **ViewModel** (`EpisodeListViewModel`, `EpisodeDetailViewModel`) — управление состоянием UI
- **Composable** — экраны на Jetpack Compose

## Состояния UI

Каждый экран поддерживает три состояния:
- **Loading** — отображается `CircularProgressIndicator`
- **Content** — основной контент экрана
- **Error** — сообщение об ошибке с кнопкой "Retry"

## Скриншоты
![alt text](<Снимок экрана 2026-02-27 в 18.20.47.png>)
![alt text](<Снимок экрана 2026-02-27 в 18.20.57.png>)
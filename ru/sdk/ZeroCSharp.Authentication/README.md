> Машинный перевод · [Оригинал](../../../sdk/ZeroCSharp.Authentication/README.md)

<a id="zerocsharpauthentication"></a>
# ZeroCSharp.Подлинность

Защита нативных HTTP-маршрутов в приложении 003. Ссылка на этот пакет в той же версии, что и ZeroCSharp.Sdk. Это приводит к ZeroCSharp.HttpServer.

    using System.Security.Claims;
    using Microsoft.AspNetCore.Authentication;
    using Microsoft.AspNetCore.Builder;
    using Microsoft.AspNetCore.Http;

    using var app = WebApplication.Create();
    var sessions = new CookieSessions("https://app.example", ResolveUser);
    app.UseAuthentication(sessions, ValidateBearer);
    app.UseAuthorization();
    app.MapGet("/me", ctx => ctx.User.Identity.Name).RequireAuthorization();
    app.MapGet("/billing", () => "billing").RequireRole("Admin");
    app.Run(5080);

Снабжение `ResolveUser(string subject)` и `ValidateBearer(string token)`Каждый возвращается a `ClaimsPrincipal` с непустым типом аутентификации личности на успех или нулевой на отказ. Решитель загружает текущие роли по каждому запросу. Используйте стабильные идентификаторы субъектов, которые никогда не переустанавливаются. Валидируйте учетные данные в вашем приложении. Обратный вызов на предъявителя должен проверить токен, включая его срок службы и предназначенный Этот пакет не содержит базы паролей или парсера JWT. Отключите любую схему, если она не используется. Явный заголовок авторизации имеет приоритет, даже если он недействителен.

<a id="sessions"></a>
## Сессии

Обслуживайте через доверенный HTTPS-прокси. Держите обычный HTTP-слушатель закрытым и пересылайте Origin без изменений. Настройте точное публичное HTTPS-происхождение без следующего слэша. Режим cookie требует этого происхождения для небезопасных запросов и WebSocket Обновления. Сохраняйте GET, HEAD и OPTIONS только для чтения. Используйте POST с этим источником для входа или выхода. Установите файлы cookie перед написанием ответа.

    app.MapPost("/login", async ctx =>
    {
        string subject = VerifyCredentials(ctx.Request);
        if (subject == null) return Results.StatusCode(401);
        if (!await ctx.SignInAsync(subject)) return Results.StatusCode(503);
        return Results.NoContent();
    });
    app.MapPost("/logout", async ctx =>
    {
        await ctx.SignOutAsync();
        return Results.NoContent();
    }).RequireAuthorization();

Зарегистрируйте маршруты перед звонком `Run`Поставка `VerifyCredentials` никогда не используйте клиентский идентификатор напрямую. Вход поворачивает представленный сеанс и выдает новый 256-битный случайный идентификатор в Secure, HttpOnly, SameSite= Строгое, только для хоста cookie. Вывод из системы отменяет его и истекает срок действия cookie. Изменение вступает в силу по следующему запросу. Сделайте не более одного изменения за запрос.

Держите один магазин на приложение на своем сервере планировщик.
64 слота по умолчанию, каждый из которых имеет один идентификатор от 1 до 128 единиц UTF-16 и один идентификатор
Ключ сеанса. `capacity` (1-65536) и `lifetimeSeconds` (1-й)
86400, по умолчанию 1800) для настройки пределов.
Полный магазин возвращает ложные данные с входа и сохраняет сеансы в реальном времени. Перезапуск сервера очищает сеансы. Магазин локальный для одного процесса. Аутентичные ответы по умолчанию для `Cache-Control: no-store`.

<a id="routes"></a>
## Маршруты

Использовать `RequireAuthorization()` для любого аутентифицированного пользователя, `RequireRole` Для точной роли или `RequireAuthorization(user => user.HasClaim("team", "ops"))` Все требования должны быть выполнены. `AllowAnonymous()` Пропуск требований. Маршруты открыты по умолчанию. Пропущенные учетные данные дают
401, недостаточные разрешения дают 403. Защищенный маршрут без
Промежуточное ПО авторизации не закрывается с 403.

Сохраните обратные вызовы промежуточного программного обеспечения и состояние политики для приложения. Принципалы, возвращенные обратными вызовами, должны жить через запрос. Проверяйте долгоживущие WebSocket или снова доступ к потоку событий в приложении при изменении разрешений.Промежуточное ПО запускается один раз при входе запроса.

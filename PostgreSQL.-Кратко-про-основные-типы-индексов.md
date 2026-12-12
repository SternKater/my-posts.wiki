<html>
<body>
<!--StartFragment--><!-- obsidian --><p><strong>B-Tree — стандартный индекс по умолчанию в PostgreSQL</strong>, который покрывает около 90% задач оптимизации и служит основой для составных, частичных и функциональных вариаций.</p>
<hr>
<h2 data-heading="1. Базовый B-Tree">1. Базовый B-Tree</h2>
<p>Используется автоматически, если не указан тип (<code>USING</code>). Отлично работает с операциями сравнения (<code>=</code>, <code>&#x3C;</code>, <code>&#x3C;=</code>, <code>></code>, <code>>=</code>, <code>BETWEEN</code>, <code>IN</code>), сортировкой (<code>ORDER BY</code>) и поиском по префиксу (<code>LIKE 'abc%'</code>).</p>
<pre><code class="language-sql">CREATE INDEX idx_users_email ON users (email);
</code></pre>
<ul>
<li><strong>Когда использовать:</strong> поиск по точному совпадению, диапазонам дат/чисел, сортировка.</li>
<li><strong>Когда не сработает:</strong> поиск по подстроке в середине или конце (<code>LIKE '%abc'</code>).</li>
</ul>
<hr>
<h2 data-heading="2. Составные индексы (Composite / Multicolumn)">2. Составные индексы (Composite / Multicolumn)</h2>
<p>Индекс сразу по нескольким колонкам. Критически важен <strong>порядок столбцов</strong> (правило левого префикса).</p>
<pre><code class="language-sql">CREATE INDEX idx_orders_user_status_date ON orders (user_id, status, created_at);
</code></pre>
<ul>
<li><strong>Сработает для:</strong>
<ul>
<li><code>WHERE user_id = 10</code></li>
<li><code>WHERE user_id = 10 AND status = 'paid'</code></li>
<li><code>WHERE user_id = 10 AND status = 'paid' AND created_at > '2026-01-01'</code></li>
</ul>
</li>
<li><strong>Не сработает (или сработает плохо) для:</strong>
<ul>
<li><code>WHERE status = 'paid'</code> (пропущена первая колонка <code>user_id</code>).</li>
</ul>
</li>
<li><strong>Правило по порядку:</strong> нужно ставить первыми колонки с проверкой на равенство (<code>=</code>), а в конец — колонки с диапазонами (<code>></code>, <code>&#x3C;</code>, <code>BETWEEN</code>) или сортировкой (<code>ORDER BY</code>).</li>
</ul>
<hr>
<h2 data-heading="3. Частичные индексы (Partial)">3. Частичные индексы (Partial)</h2>
<p>Индексируют только те строки, которые попадают под условие <code>WHERE</code>. Занимают мало места, быстрее обновляются и не раздуваются «мусорными» данными.</p>
<pre><code class="language-sql">-- Индексируем только активные заказы (например, их 5% от всей таблицы)
CREATE INDEX idx_orders_active ON orders (created_at) 
WHERE status IN ('new', 'processing');
</code></pre>
<ul>
<li><strong>Когда использовать:</strong>
<ul>
<li>Soft-delete (<code>WHERE deleted_at IS NULL</code>).</li>
<li>Очереди задач (<code>WHERE is_processed = false</code>).</li>
<li>Исключение частых значений (<code>WHERE status != 'archived'</code>).</li>
</ul>
</li>
<li><strong>Важно:</strong> условие в запросе <code>SELECT</code> должно логически совпадать с условием индекса, иначе планировщик его проигнорирует.</li>
</ul>
<hr>
<h2 data-heading="4. Функциональные индексы (Expression / Functional)">4. Функциональные индексы (Expression / Functional)</h2>
<p>Хранят не само значение колонки, а результат вычисления функции или выражения.</p>
<pre><code class="language-sql">-- Поиск без учета регистра
CREATE INDEX idx_users_lower_email ON users (LOWER(email));

-- Извлечение поля из JSONB
CREATE INDEX idx_events_type ON events ((payload->>'type'));
</code></pre>
<ul>
<li><strong>Как вызывать в запросе:</strong> выражение в <code>WHERE</code> должно <strong>буквально</strong> повторять выражение из индекса:</li>
</ul>
<pre><code class="language-sql">SELECT * FROM users WHERE LOWER(email) = 'test@example.com'; -- сработает
SELECT * FROM users WHERE email = 'test@example.com';        -- НЕ сработает
</code></pre>
<ul>
<li><strong>Ограничение:</strong> используемая функция должна быть детерминированной (<code>IMMUTABLE</code>), то есть всегда возвращать один и тот же результат для одних и тех же аргументов.</li>
</ul>
<hr>
<h2 data-heading="5. Покрывающие индексы (Covering / INCLUDE) — полезный бонус к B-Tree">5. Покрывающие индексы (Covering / INCLUDE) — полезный бонус к B-Tree</h2>
<p>Позволяют БД отдать данные напрямую из индекса (<code>Index Only Scan</code>), не обращаясь к самой таблице.</p>
<pre><code class="language-sql">CREATE INDEX idx_users_email_inc ON users (email) INCLUDE (name, role);
</code></pre>
<ul>
<li>Полезно для частых запросов вида <code>SELECT name, role FROM users WHERE email = '...'</code>.</li>
</ul>
<hr>
<h2 data-heading="6. Прочие типы индексов (кратко)">6. Прочие типы индексов (кратко)</h2>

Тип индекса | Для чего нужен | Примеры данных / операторов
-- | -- | --
GIN (Generalized Inverted Index) | Поиск элементов внутри составных значений | Массивы (@>), JSONB, полнотекстовый поиск (tsvector), триграммы (pg_trgm для LIKE '%abc%')
GiST (Generalized Search Tree) | Геометрия, диапазоны и нечеткий поиск | Координаты (PostGIS), типы RANGE (пересечение периодов &&), IP-адреса (inet)
BRIN (Block Range Index) | Огромные таблицы с физически отсортированными данными | Логи, метрики IoT, таймстемпы вставки (created_at). Занимает копейки места
Hash | Только строгое равенство (=) | Длинные строки/URL (в современных версиях редко лучше B-Tree)
SP-GiST | Несбалансированные структуры данных | Префиксные деревья, квадродеревья, маршрутизация IP


<hr>
<p>Мини-шпаргалка по эксплуатации</p>
<ul>
<li><strong>Создавать на бою без блокировки записи:</strong> <code>CREATE INDEX CONCURRENTLY ...</code></li>
<li><strong>Узнать, используется ли индекс:</strong> <code>EXPLAIN (ANALYZE, BUFFERS) SELECT ...</code> (смотреть <code>Index Scan</code> или <code>Index Only Scan</code>).</li>
</ul><!--EndFragment-->
</body>
</html>
# -RankVault-Flask-API-TDD-asoslari-POST-scores-
**RankVault** loyihasi uchun `POST /scores` endpoint’ini **TDD (RED → GREEN → REFACTOR)** sikli va **triangulation** (kamida ikkita har xil kirish qiymati bilan sinash) tamoyili asosida qurish bo‘yicha to‘liq yo‘riqnoma va kod.

---

### Loyiha tuzilmasi

```text
rankvault/
├── app/
│   ├── __init__.py
│   ├── models.py
│   └── routes.py
└── tests/
    └── test_scores.py

```

---

### 1-bosqich: RED — Avval muvaffaqiyatsiz test yozing

Endpoint va model hali tayyor emas. `tests/test_scores.py` faylida kamida **ikkita har xil foydalanuvchi va ball qiymati** bilan test yozing (triangulation): faqat bitta holat emas, har qanday to‘g‘ri JSON kirishni qabul qilib, `Score` jadvaliga saqlashi tekshiriladi.

```python
# tests/test_scores.py
import pytest
from app import create_app, db
from app.models import Score


@pytest.fixture
def client():
    app = create_app(
        {
            "TESTING": True,
            "SQLALCHEMY_DATABASE_URI": "sqlite:///:memory:",
            "SQLALCHEMY_TRACK_MODIFICATIONS": False,
        }
    )
    with app.app_context():
        db.create_all()
        yield app.test_client()
        db.session.remove()
        db.drop_all()


@pytest.mark.parametrize(
    "payload",
    [
        {"player": "ali", "points": 120},
        {"player": "malika", "points": 450},
    ],
)
def test_post_scores_creates_score_in_db(client, payload):
    response = client.post("/scores", json=payload)

    assert response.status_code == 201
    data = response.get_json()
    assert data["player"] == payload["player"]
    assert data["points"] == payload["points"]
    assert "id" in data

    saved_scores = Score.query.all()
    assert len(saved_scores) == 1
    assert saved_scores[0].player == payload["player"]
    assert saved_scores[0].points == payload["points"]


def test_post_scores_appends_multiple_records(client):
    first = {"player": "jasur", "points": 80}
    second = {"player": "laylo", "points": 310}

    res1 = client.post("/scores", json=first)
    res2 = client.post("/scores", json=second)

    assert res1.status_code == 201
    assert res2.status_code == 201
    assert Score.query.count() == 2

```

Testni ishga tushiring — u **yiqilishi (RED)** kerak:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add triangulation tests for POST /scores"

```

---

### 2-bosqich: GREEN — Testdan o‘tadigan minimal, umumiy kod yozing

Qiymatlarni qattiq yozmasdan (`hardcode` qilmasdan), kiruvchi JSON’dan `player` va `points` maydonlarini olib, `Score` modeliga saqlaydigan haqiqiy mantiqni yozing.

```python
# app/models.py
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


class Score(db.Model):
    __tablename__ = "scores"

    id = db.Column(db.Integer, primary_key=True)
    player = db.Column(db.String(80), nullable=False)
    points = db.Column(db.Integer, nullable=False)

    def to_dict(self):
        return {
            "id": self.id,
            "player": self.player,
            "points": self.points,
        }

```

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if isinstance(points, bool) or not isinstance(points, int):
        return jsonify({"error": "points must be an integer"}), 400

    score = Score(player=player.strip(), points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201

```

```python
# app/__init__.py
from flask import Flask
from .models import db
from .routes import scores_bp


def create_app(test_config=None):
    app = Flask(__name__)
    app.config.from_mapping(
        SQLALCHEMY_DATABASE_URI="sqlite:///rankvault.db",
        SQLALCHEMY_TRACK_MODIFICATIONS=False,
    )
    if test_config:
        app.config.update(test_config)

    db.init_app(app)
    app.register_blueprint(scores_bp)

    with app.app_context():
        db.create_all()

    return app

```

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/
git commit -m "feat(green): implement POST /scores with Score model persistence"

```

---

### 3-bosqich: REFACTOR — Kodni tozalang va xato holatlarini tekshiring

Mantiq ishlagach, validatsiya yoki serializatsiya qismini tartibga soling va noto‘g‘ri kirishlar (masalan, bo‘sh `player` yoki butun son bo‘lmagan `points`) uchun test qo‘shing, so‘ng yana `pytest` bilan tasdiqlang:

```python
# tests/test_scores.py ga qo'shish mumkin bo'lgan tekshiruv
@pytest.mark.parametrize(
    "bad_payload",
    [
        {"player": "", "points": 100},
        {"player": "ali", "points": "not-an-int"},
        {"player": "ali", "points": True},
        {},
    ],
)
def test_post_scores_rejects_invalid_payload(client, bad_payload):
    response = client.post("/scores", json=bad_payload)

    assert response.status_code == 400
    assert Score.query.count() == 0

```

```bash
pytest
git add app/ tests/test_scores.py
git commit -m "refactor: validate payload types and add invalid input tests"

```

---

### Tekshiruv ro‘yxati

* `tests/test_scores.py` faylida `@pytest.mark.parametrize` orqali kamida 2 xil to‘g‘ri kirish tekshirilgan.
* `POST /scores` har qanday to‘g‘ri `player` va `points` qiymatini qabul qilib, bazaga yangi `Score` qatori qo‘shadi.
* `git log --oneline` natijasida RED va GREEN bosqichlari alohida commit’larda ko‘rinadi.
* **RankVault** loyihasida `GET /scores` reyting endpoint’ini **TDD (RED → GREEN → REFACTOR)** sikli bilan qurish: natijalar ballar bo‘yicha kamayish tartibida (`points` DESC) qaytariladi.

---

### 1-bosqich: RED — Reyting tartibi va bo‘sh ro‘yxat uchun test yozing

Avval `tests/test_scores.py` fayliga `GET /scores` endpoint’i uchun testlarni qo‘shing. Unda **bo‘sh baza**, **kamayish tartibida saralash** va **triangulation** (har xil ball to‘plamlari) tekshiriladi.

```python
# tests/test_scores.py (davomi)


def test_get_scores_returns_empty_list_when_no_scores(client):
    response = client.get("/scores")

    assert response.status_code == 200
    assert response.get_json() == []


@pytest.mark.parametrize(
    "entries, expected_order",
    [
        (
            [
                {"player": "ali", "points": 120},
                {"player": "malika", "points": 450},
                {"player": "jasur", "points": 280},
            ],
            [("malika", 450), ("jasur", 280), ("ali", 120)],
        ),
        (
            [
                {"player": "laylo", "points": 50},
                {"player": "sardor", "points": 900},
            ],
            [("sardor", 900), ("laylo", 50)],
        ),
    ],
)
def test_get_scores_returns_leaderboard_sorted_desc(client, entries, expected_order):
    for item in entries:
        client.post("/scores", json=item)

    response = client.get("/scores")

    assert response.status_code == 200
    data = response.get_json()
    assert [(row["player"], row["points"]) for row in data] == expected_order

```

Testni ishga tushiring — `404 Not Found` yoki `405 Method Not Allowed` xatosi bilan **yiqilishi (RED)** kerak:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add leaderboard sorting tests for GET /scores"

```

---

### 2-bosqich: GREEN — `GET /scores` endpoint’ini yozing

`app/routes.py` faylida `Score` jadvalidagi yozuvlarni `points` bo‘yicha kamayish tartibida (`Score.points.desc()`) o‘qib, JSON ro‘yxat ko‘rinishida qaytaradigan mantiqni qo‘shing.

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if isinstance(points, bool) or not isinstance(points, int):
        return jsonify({"error": "points must be an integer"}), 400

    score = Score(player=player.strip(), points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201


@scores_bp.get("/scores")
def list_scores():
    scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    return jsonify([score.to_dict() for score in scores]), 200

```

> `Score.id.asc()` ikkilamchi tartiblash bir xil ball to‘plagan o‘yinchilar orasida oldinroq kiritilgan natijani yuqorida saqlab, barqaror (deterministic) reyting beradi.

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): implement GET /scores sorted by points descending"

```

---

### 3-bosqich: REFACTOR — Teng ballar holatini test bilan mustahkamlang

Ikkilamchi saralash (`Score.id.asc()`) mantiqini tekshirish uchun teng ballar holatiga oid test qo‘shing va kodni yakuniy ko‘rikdan o‘tkazing:

```python
# tests/test_scores.py (davomi)


def test_get_scores_preserves_insertion_order_on_tie(client):
    client.post("/scores", json={"player": "birinchi", "points": 300})
    client.post("/scores", json={"player": "ikkinchi", "points": 300})

    response = client.get("/scores")

    assert response.status_code == 200
    players = [row["player"] for row in response.get_json()]
    assert players == ["birinchi", "ikkinchi"]

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: add tie-breaker test for GET /scores leaderboard"

```
**RankVault** `GET /scores` endpoint’iga `?limit=N` query parametri orqali **Top-N** reytingni qo‘shish bo‘yicha **TDD (RED → GREEN → REFACTOR)** sikli.

---

### 1-bosqich: RED — Top-N cheklovi va noto‘g‘ri `limit` uchun test yozing

`tests/test_scores.py` fayliga `limit` parametri bo‘yicha testlarni qo‘shing:

* **Triangulation:** har xil `limit` qiymatlari (`limit=1`, `limit=2`) bilan eng yuqori `N` natija qaytishini tekshirish.
* **Chegara va xato holatlari:** `limit` berilmasa barcha natija qaytishi, noto‘g‘ri qiymat (`0`, manfiy son yoki matn) yuborilganda `400` qaytishi.

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "limit_value, expected_players",
    [
        (1, ["sardor"]),
        (2, ["sardor", "malika"]),
    ],
)
def test_get_scores_respects_limit_param(client, limit_value, expected_players):
    entries = [
        {"player": "ali", "points": 120},
        {"player": "malika", "points": 450},
        {"player": "sardor", "points": 900},
        {"player": "jasur", "points": 280},
    ]
    for item in entries:
        client.post("/scores", json=item)

    response = client.get(f"/scores?limit={limit_value}")

    assert response.status_code == 200
    players = [row["player"] for row in response.get_json()]
    assert players == expected_players


@pytest.mark.parametrize("bad_limit", ["0", "-3", "abc"])
def test_get_scores_rejects_invalid_limit(client, bad_limit):
    response = client.get(f"/scores?limit={bad_limit}")

    assert response.status_code == 400

```

Testni ishga tushiring — hozircha `limit` parametri tekshirilmaydi va noto‘g‘ri `limit` uchun `200` qaytaradi, demak test **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add Top-N limit and validation tests for GET /scores"

```

---

### 2-bosqich: GREEN — `limit` query parametrini `list_scores` ga qo‘shing

`app/routes.py` faylida `request.args.get("limit")` ni o‘qing, musbat butun son ekanligini tekshiring va SQLAlchemy so‘roviga `.limit(...)` qo‘llang:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _parse_positive_limit(raw_limit):
    if raw_limit is None:
        return None, None
    try:
        limit = int(raw_limit)
    except (TypeError, ValueError):
        return None, "limit must be a positive integer"
    if limit <= 0:
        return None, "limit must be a positive integer"
    return limit, None


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if isinstance(points, bool) or not isinstance(points, int):
        return jsonify({"error": "points must be an integer"}), 400

    score = Score(player=player.strip(), points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201


@scores_bp.get("/scores")
def list_scores():
    limit, error = _parse_positive_limit(request.args.get("limit"))
    if error:
        return jsonify({"error": error}), 400

    query = Score.query.order_by(Score.points.desc(), Score.id.asc())
    if limit is not None:
        query = query.limit(limit)

    scores = query.all()
    return jsonify([score.to_dict() for score in scores]), 200

```

Testlarni qayta ishga tushiring — barcha testlar **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): support ?limit=N query parameter on GET /scores"

```

---

### 3-bosqich: REFACTOR — `limit` bazadagi yozuvlar sonidan katta bo‘lganda tekshiring

`limit` mavjud yozuvlardan katta bo‘lganda (masalan, 2 ta yozuv bor, `limit=10`) xato bermasdan bor yozuvlarni qaytarishini tasdiqlang:

```python
# tests/test_scores.py (davomi)


def test_get_scores_limit_larger_than_total_returns_all(client):
    client.post("/scores", json={"player": "ali", "points": 100})
    client.post("/scores", json={"player": "malika", "points": 200})

    response = client.get("/scores?limit=10")

    assert response.status_code == 200
    players = [row["player"] for row in response.get_json()]
    assert players == ["malika", "ali"]

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify limit exceeding available score count"

```
**RankVault** `POST /scores` endpoint’ida bir xil o‘yinchi (`player`) qayta yuborilganda **faqat eng yuqori ball (`points`)** saqlanadigan **UPSERT (max-score)** mantiqni **TDD (RED → GREEN → REFACTOR)** sikli bilan yozish.

---

### 1-bosqich: RED — Yangi yuqori ball va pastroq ball holatlari uchun test yozing

`tests/test_scores.py` fayliga bir xil o‘yinchi uchun:

* **Yangi ball yuqoriroq bo‘lsa:** `points` yangilanadi va bazada faqat 1 ta yozuv qoladi.
* **Yangi ball pastroq yoki teng bo‘lsa:** eski yuqori ball saqlanib qoladi va bazada dublikat qator yaratilmaydi.

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "first_points, second_points, expected_points",
    [
        (150, 420, 420),  # yuqoriroq ball kelsa -> yangilanadi
        (500, 230, 500),  # pastroq ball kelsa -> eski ball saqlanadi
        (300, 300, 300),  # teng ball kelsa -> qiymat o'zgarmaydi
    ],
)
def test_post_scores_keeps_only_highest_score_per_player(
    client, first_points, second_points, expected_points
):
    res1 = client.post("/scores", json={"player": "ali", "points": first_points})
    res2 = client.post("/scores", json={"player": "ali", "points": second_points})

    assert res1.status_code == 201
    assert res2.status_code in (200, 201)

    assert Score.query.count() == 1
    saved = Score.query.filter_by(player="ali").one()
    assert saved.points == expected_points

    data = res2.get_json()
    assert data["player"] == "ali"
    assert data["points"] == expected_points

```

Testni ishga tushiring — hozir har safar yangi `Score` qatori qo‘shiladi (`Score.query.count() == 2` bo‘ladi), demak test **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): test keeping only highest score per player on POST /scores"

```

---

### 2-bosqich: GREEN — `player` bo‘yicha mavjud yozuvni tekshirib, eng yuqori ballni saqlang

`app/routes.py` ichidagi `create_score` funksiyasini o‘yinchi allaqachon mavjudligini tekshiradigan qilib yangilang:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _parse_positive_limit(raw_limit):
    if raw_limit is None:
        return None, None
    try:
        limit = int(raw_limit)
    except (TypeError, ValueError):
        return None, "limit must be a positive integer"
    if limit <= 0:
        return None, "limit must be a positive integer"
    return limit, None


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if isinstance(points, bool) or not isinstance(points, int):
        return jsonify({"error": "points must be an integer"}), 400

    normalized_player = player.strip()
    existing = Score.query.filter_by(player=normalized_player).first()

    if existing is None:
        score = Score(player=normalized_player, points=points)
        db.session.add(score)
        db.session.commit()
        return jsonify(score.to_dict()), 201

    if points > existing.points:
        existing.points = points
        db.session.commit()

    return jsonify(existing.to_dict()), 200

```

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): upsert highest score per player in POST /scores"

```

---

### 3-bosqich: REFACTOR — Bo‘shliqlar bilan yuborilgan o‘yinchi nomini tekshiring

Masalan, avval `"ali"` saqlangan bo‘lsa, keyin `"  ali  "` yuborilganda ham o‘sha bitta yozuv topilib, ball faqat yuqori bo‘lsa yangilanishini test bilan mustahkamlang:

```python
# tests/test_scores.py (davomi)


def test_post_scores_normalizes_player_name_on_update(client):
    client.post("/scores", json={"player": "malika", "points": 200})
    response = client.post("/scores", json={"player": "  malika  ", "points": 600})

    assert response.status_code == 200
    assert Score.query.count() == 1
    assert Score.query.filter_by(player="malika").one().points == 600

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify whitespace-trimmed player matching on score update"

```
**RankVault** loyihasida bitta o‘yinchi natijasini qaytaruvchi `GET /scores/<player>` endpoint’ini **TDD (RED → GREEN → REFACTOR)** sikli bilan qurish: o‘yinchi topilsa `200 OK` va uning ma’lumoti (`id`, `player`, `points`), topilmasa `404 Not Found` qaytariladi.

---

### 1-bosqich: RED — Mavjud va mavjud bo‘lmagan o‘yinchi uchun test yozing

`tests/test_scores.py` fayliga ikki xil o‘yinchi bilan **triangulation** testi hamda topilmagan o‘yinchi uchun `404` testini qo‘shing:

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "player, points",
    [
        ("ali", 320),
        ("malika", 780),
    ],
)
def test_get_score_by_player_returns_player_record(client, player, points):
    client.post("/scores", json={"player": player, "points": points})

    response = client.get(f"/scores/{player}")

    assert response.status_code == 200
    data = response.get_json()
    assert data["player"] == player
    assert data["points"] == points
    assert "id" in data


def test_get_score_by_player_returns_404_when_not_found(client):
    response = client.get("/scores/noma_lum_oyinchi")

    assert response.status_code == 404
    assert response.get_json() == {"error": "player not found"}

```

Testni ishga tushiring — marshrut hali mavjud emasligi sababli test **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add tests for GET /scores/<player>"

```

---

### 2-bosqich: GREEN — `GET /scores/<player>` endpoint’ini yozing

`app/routes.py` faylida `player` nomi bo‘yicha `Score` jadvalidan qidiradigan va topilmasa `404` qaytaradigan endpoint’ni qo‘shing:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _parse_positive_limit(raw_limit):
    if raw_limit is None:
        return None, None
    try:
        limit = int(raw_limit)
    except (TypeError, ValueError):
        return None, "limit must be a positive integer"
    if limit <= 0:
        return None, "limit must be a positive integer"
    return limit, None


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if isinstance(points, bool) or not isinstance(points, int):
        return jsonify({"error": "points must be an integer"}), 400

    normalized_player = player.strip()
    existing = Score.query.filter_by(player=normalized_player).first()

    if existing is None:
        score = Score(player=normalized_player, points=points)
        db.session.add(score)
        db.session.commit()
        return jsonify(score.to_dict()), 201

    if points > existing.points:
        existing.points = points
        db.session.commit()

    return jsonify(existing.to_dict()), 200


@scores_bp.get("/scores")
def list_scores():
    limit, error = _parse_positive_limit(request.args.get("limit"))
    if error:
        return jsonify({"error": error}), 400

    query = Score.query.order_by(Score.points.desc(), Score.id.asc())
    if limit is not None:
        query = query.limit(limit)

    scores = query.all()
    return jsonify([score.to_dict() for score in scores]), 200


@scores_bp.get("/scores/<string:player>")
def get_player_score(player):
    normalized_player = player.strip()
    if not normalized_player:
        return jsonify({"error": "player not found"}), 404

    score = Score.query.filter_by(player=normalized_player).first()
    if score is None:
        return jsonify({"error": "player not found"}), 404

    return jsonify(score.to_dict()), 200

```

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): implement GET /scores/<player> endpoint"

```

---

### 3-bosqich: REFACTOR — Yangilangan ball va URL bo‘shliqlarini tekshiring

Bir xil o‘yinchi uchun yangi yuqori ball yuborilgandan so‘ng `GET /scores/<player>` aynan yangilangan qiymatni qaytarishini test bilan tasdiqlang:

```python
# tests/test_scores.py (davomi)


def test_get_score_by_player_reflects_updated_high_score(client):
    client.post("/scores", json={"player": "jasur", "points": 140})
    client.post("/scores", json={"player": "jasur", "points": 510})

    response = client.get("/scores/jasur")

    assert response.status_code == 200
    assert response.get_json()["points"] == 510

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify GET /scores/<player> returns updated high score"

```
**RankVault** loyihasida o‘yinchi natijasini bazadan o‘chiruvchi `DELETE /scores/<player>` endpoint’ini **TDD (RED → GREEN → REFACTOR)** sikli bilan qurish: o‘yinchi topilsa yozuv o‘chiriladi (`204 No Content` yoki `200 OK`), topilmasa `404 Not Found` qaytariladi.

---

### 1-bosqich: RED — O‘chirish va topilmagan o‘yinchi uchun test yozing

`tests/test_scores.py` fayliga ikki xil o‘yinchi bilan **triangulation** testi hamda topilmagan o‘yinchi uchun `404` testini qo‘shing:

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "target_player, remaining_player",
    [
        ("ali", "malika"),
        ("malika", "ali"),
    ],
)
def test_delete_score_removes_only_target_player(client, target_player, remaining_player):
    client.post("/scores", json={"player": "ali", "points": 320})
    client.post("/scores", json={"player": "malika", "points": 780})

    response = client.delete(f"/scores/{target_player}")

    assert response.status_code == 204
    assert response.data == b""
    assert Score.query.filter_by(player=target_player).first() is None
    assert Score.query.filter_by(player=remaining_player).first() is not None


def test_delete_score_returns_404_when_player_not_found(client):
    response = client.delete("/scores/noma_lum_oyinchi")

    assert response.status_code == 404
    assert response.get_json() == {"error": "player not found"}

```

Testni ishga tushiring — `DELETE` metodi hali ulanmagani sababli `405 Method Not Allowed` xatosi bilan **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add tests for DELETE /scores/<player>"

```

---

### 2-bosqich: GREEN — `DELETE /scores/<player>` endpoint’ini yozing

`app/routes.py` faylida `player` bo‘yicha yozuvni qidirib, topilsa `db.session.delete()` orqali o‘chiradigan va `204` qaytaradigan endpoint’ni qo‘shing:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _parse_positive_limit(raw_limit):
    if raw_limit is None:
        return None, None
    try:
        limit = int(raw_limit)
    except (TypeError, ValueError):
        return None, "limit must be a positive integer"
    if limit <= 0:
        return None, "limit must be a positive integer"
    return limit, None


def _find_score_by_player(raw_player):
    normalized_player = raw_player.strip()
    if not normalized_player:
        return None
    return Score.query.filter_by(player=normalized_player).first()


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if isinstance(points, bool) or not isinstance(points, int):
        return jsonify({"error": "points must be an integer"}), 400

    normalized_player = player.strip()
    existing = Score.query.filter_by(player=normalized_player).first()

    if existing is None:
        score = Score(player=normalized_player, points=points)
        db.session.add(score)
        db.session.commit()
        return jsonify(score.to_dict()), 201

    if points > existing.points:
        existing.points = points
        db.session.commit()

    return jsonify(existing.to_dict()), 200


@scores_bp.get("/scores")
def list_scores():
    limit, error = _parse_positive_limit(request.args.get("limit"))
    if error:
        return jsonify({"error": error}), 400

    query = Score.query.order_by(Score.points.desc(), Score.id.asc())
    if limit is not None:
        query = query.limit(limit)

    scores = query.all()
    return jsonify([score.to_dict() for score in scores]), 200


@scores_bp.get("/scores/<string:player>")
def get_player_score(player):
    score = _find_score_by_player(player)
    if score is None:
        return jsonify({"error": "player not found"}), 404

    return jsonify(score.to_dict()), 200


@scores_bp.delete("/scores/<string:player>")
def delete_player_score(player):
    score = _find_score_by_player(player)
    if score is None:
        return jsonify({"error": "player not found"}), 404

    db.session.delete(score)
    db.session.commit()
    return "", 204

```

> E’tibor bering: `GET /scores/<player>` va `DELETE /scores/<player>` ichidagi umumiy qidiruv mantiqi `_find_score_by_player()` yordamchi funksiyasiga chiqarildi.

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): implement DELETE /scores/<player> endpoint"

```

---

### 3-bosqich: REFACTOR — Qayta o‘chirish (idempotency) holatini tekshiring

O‘chirilgan o‘yinchiga ikkinchi marta `DELETE` so‘rovi yuborilganda `404` qaytishini va `GET /scores` reytingidan o‘chganini test bilan tasdiqlang:

```python
# tests/test_scores.py (davomi)


def test_delete_score_twice_returns_404_on_second_attempt(client):
    client.post("/scores", json={"player": "jasur", "points": 250})

    first_delete = client.delete("/scores/jasur")
    second_delete = client.delete("/scores/jasur")

    assert first_delete.status_code == 204
    assert second_delete.status_code == 404
    assert client.get("/scores").get_json() == []

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify repeated DELETE returns 404 and updates leaderboard"

```

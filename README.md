```text
█      ███  ████   ███   ████ █████ █   █ █████ 
█     █   █ █   █ █   █ █     █     ██  █   █   
█     █████ ████  █████ █  ██ ████  █ █ █   █   
█     █   █ █   █ █   █ █   █ █     █  ██   █   
█████ █   █ ████  █   █  ███  █████ █   █   █   
```

*Test-Repository für LabAgent - Assistenzsystem für ein Elektroniklabor
(Messgeräte-Ansteuerung, Messabläufe, Simulation, Dokumentation).*

## Beispiel

Ein kleines Pong-Spiel mit der Python-Standardbibliothek (`turtle`) – zwei
Spieler, Spieler A steuert mit W/S, Spieler B mit den Pfeiltasten:

```python
import turtle

# Spielfeld
feld = turtle.Screen()
feld.title("Pong")
feld.bgcolor("black")
feld.setup(width=800, height=600)
feld.tracer(0)

# Mittellinie
linie = turtle.Turtle()
linie.color("grey")
linie.hideturtle()
linie.penup()
linie.goto(0, 250)
linie.pendown()
linie.goto(0, -250)

# Punktestand
score_a, score_b = 0, 0
anzeige = turtle.Turtle()
anzeige.color("white")
anzeige.penup()
anzeige.hideturtle()
anzeige.goto(0, 260)
anzeige.write(f"Spieler A: {score_a}  Spieler B: {score_b}",
              align="center", font=("Courier", 14, "normal"))

# Paddel
def neues_paddel(x):
    p = turtle.Turtle()
    p.shape("square")
    p.color("white")
    p.shapesize(stretch_wid=5, stretch_len=1)   # 20x100 Pixel
    p.penup()
    p.goto(x, 0)
    return p

paddle_a = neues_paddel(-350)
paddle_b = neues_paddel(350)

# Ball
ball = turtle.Turtle()
ball.shape("square")
ball.color("white")
ball.penup()
ball.goto(0, 0)
ball.dx, ball.dy = 0.3, 0.3              # Bewegung pro Frame

# Steuerung: Spieler A mit W/S, Spieler B mit Pfeiltasten
def bewege(p, dy):
    p.sety(max(-250, min(250, p.ycor() + dy)))

feld.listen()
feld.onkeypress(lambda: bewege(paddle_a, 20), "w")
feld.onkeypress(lambda: bewege(paddle_a, -20), "s")
feld.onkeypress(lambda: bewege(paddle_b, 20), "Up")
feld.onkeypress(lambda: bewege(paddle_b, -20), "Down")

def punkt(fuer):
    global score_a, score_b
    if fuer == "a":
        score_a += 1
    else:
        score_b += 1
    anzeige.clear()
    anzeige.write(f"Spieler A: {score_a}  Spieler B: {score_b}",
                  align="center", font=("Courier", 14, "normal"))
    ball.goto(0, 0)
    ball.dx *= -1                       # Ball Richtung Verlierer neu starten

# Spielschleife
while True:
    feld.update()

    ball.setx(ball.xcor() + ball.dx)
    ball.sety(ball.ycor() + ball.dy)

    # Abprallen an oben/unten
    if ball.ycor() > 290 or ball.ycor() < -290:
        ball.sety(max(-290, min(290, ball.ycor())))
        ball.dy *= -1

    # Abprallen am Paddel
    for p in (paddle_a, paddle_b):
        if abs(ball.xcor() - p.xcor()) < 25 and abs(ball.ycor() - p.ycor()) < 60:
            ball.setx(p.xcor() - 25 if ball.dx > 0 else p.xcor() + 25)
            ball.dx *= -1

    # Tor: Ball hinter der Grundlinie
    if ball.xcor() > 390:
        punkt("a")
    if ball.xcor() < -390:
        punkt("b")
```

## Inhalt

- `README.md` - diese Datei
- `Index.md` - automatisch generierte Workspace-Übersicht (wird bei
  Verzeichnisänderungen neu erzeugt, manuelle Änderungen gehen verloren)
- `scripts/` - Batch-Hilfsskripte, u. a. für den GitHub-Login über den
  Git Credential Manager

## Workspace-Struktur

| Ordner          | Zweck                                  |
| --------------- | -------------------------------------- |
| `statemachines/`| Statemachine-Definitionen              |
| `protokolle/`   | Zustands-/Messprotokolle               |
| `prozeduren/`   | Prüfprozeduren                         |
| `dokumente/`    | Dokumente (Datenblätter, Handbücher)   |

## Hinweise

- `gcm_trace.log` und `gcm_login_out.txt` sind lokale Ausgabe-/Logdateien
  des Git-Credential-Managers und gehören nicht in die Versionskontrolle.

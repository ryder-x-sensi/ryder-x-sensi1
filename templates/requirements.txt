from flask import Flask, render_template, request
import os

app = Flask(__name__)

DEVICES = {
    "TECNO": [
        "POP 9", "POP 8", "Spark 20",
        "Spark 30", "Camon 30", "Pova 6"
    ],
    "Infinix": ["Hot 40", "Hot 50", "Note 40", "GT 20 Pro"],
    "Samsung": ["Galaxy A15", "Galaxy A25", "Galaxy S24"],
    "iPhone": ["iPhone 11", "iPhone 12", "iPhone 13", "iPhone 15"],
    "Xiaomi": ["Redmi 12", "Redmi Note 13", "Poco X6"],
    "OPPO": ["A18", "A38", "Reno 11"],
    "Vivo": ["Y27", "Y36", "V30"],
    "Realme": ["C55", "C67"],
    "Google": ["Pixel 7", "Pixel 8", "Pixel 9"],
    "Other": ["Other model"]
}

STYLES = {
    "Balanced": [185, 180, 175, 165, 95, 145],
    "Fast Swipe": [193, 190, 185, 175, 100, 155],
    "Steady Aim": [175, 170, 165, 155, 90, 135],
    "Low Sensitivity": [160, 155, 150, 140, 85, 120]
}

NAMES = [
    "General", "Red Dot", "2x Scope",
    "4x Scope", "Sniper Scope", "Free Look"
]

@app.route("/", methods=["GET", "POST"])
def home():
    result = None
    brand = "TECNO"
    model = "POP 9"
    style = "Balanced"
    game = "Free Fire"
    scale = 200

    if request.method == "POST":
        brand = request.form.get("brand", "TECNO")
        model = request.form.get("model", "POP 9")
        style = request.form.get("style", "Balanced")
        game = request.form.get("game", "Free Fire")
        scale = int(request.form.get("scale", 200))

        if scale not in [100, 200]:
            scale = 200

        values = STYLES.get(style, STYLES["Balanced"])

        if scale == 100:
            values = [round(v / 2) for v in values]

        result = dict(zip(NAMES, values))

    return render_template(
        "index.html",
        devices=DEVICES,
        result=result,
        brand=brand,
        model=model,
        style=style,
        game=game,
        scale=scale
    )

if __name__ == "__main__":
    app.run(
        host="0.0.0.0",
        port=int(os.environ.get("PORT", 5000))
    )

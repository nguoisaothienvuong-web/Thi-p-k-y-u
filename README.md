<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thiệp mời kỉ yếu</title>
<style>
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #fff0f5;
  font-family: 'Segoe UI', sans-serif;
}
.card {
  width: 300px;
  height: 420px;
  perspective: 1200px;
}
.inner {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 1s;
}
.card.open .inner {
  transform: rotateY(-180deg);
}
.front, .back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.15);
}
.front {
  background: linear-gradient(135deg, #ffd6e8, #fff);
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 22px;
  font-weight: 600;
  color: #c94f7c;
}
.back {
  background: #ffffff;
  transform: rotateY(180deg);
  padding: 20px;
  text-align: center;
  color: #c94f7c;
  line-height: 1.6;
}
.back h3 {
  margin-top: 10px;
}
.small {
  font-size: 14px;
  color: #a05a7a;
}
</style>
</head>
<body>

<div class="card" onclick="this.classList.toggle('open')">
  <div class="inner">
    <div class="front">
      ✿ Thiệp mời kỉ yếu ✿
    </div>
    <div class="back">
      <h3>Thân mời ♡</h3>
      <p>
        Vào ngày <b>08/02</b><br>
        tại <b>Trường THPT Định Hoá</b><br>
        lúc <b>9:30 sáng</b>
      </p>
      <p>
        iemm trân trọng mời<br>
        <b>chị & chị bé</b><br>
        đến chụp kỉ yếu cùng iemm nha
      </p>
      <p class="small">♡ hẹn gặp lại ♡</p>
    </div>
  </div>
</div>

</body>
</html>

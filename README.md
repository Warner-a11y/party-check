<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>领取成功</title>
    <style>
        body { background: #000; color: #fff; text-align: center; padding: 20px; }
        h2 { color: #d4af37; }
        img { max-width: 100%; border-radius: 12px; margin: 10px 0; }
    </style>
</head>
<body>
    <h2>🎉 恭喜，{{name}}！</h2>
    <p>你的专属纪念卡已生成，长按保存</p>

    <!-- 示例图片，后面换成你的 -->
    <img src="https://picsum.photos/id/101/800/600.jpg">
    <img src="https://picsum.photos/id/102/800/600.jpg">

<script>
let params = new URLSearchParams(window.location.search);
let name = params.get("name");
document.querySelector("h2").innerHTML = "🎉 恭喜，" + name + "！";
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="az">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>M3U Editor</title>
    <style>
        body { font-family: sans-serif; margin: 20px; background: #f4f4f9; }
        .container { max-width: 800px; margin: auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        textarea { width: 100%; height: 200px; margin-bottom: 10px; border: 1px solid #ccc; border-radius: 4px; padding: 10px; }
        .controls { margin-bottom: 20px; }
        button { padding: 10px 15px; cursor: pointer; background: #28a745; color: white; border: none; border-radius: 4px; }
        button:hover { background: #218838; }
        #playlist-items { list-style: none; padding: 0; }
        .item { display: flex; justify-content: space-between; padding: 10px; border-bottom: 1px solid #eee; align-items: center; }
        .item input { flex: 1; margin-right: 10px; padding: 5px; }
        .remove-btn { background: #dc3545; }
    </style>
</head>
<body>

<div class="container">
    <h2>M3U Playlist Editor</h2>
    <div class="controls">
        <input type="file" id="fileInput" accept=".m3u,.m3u8">
        <button onclick="downloadM3U()">Faylı Yüklə (M3U)</button>
    </div>
    
    <div id="playlist-items"></div>
</div>

<script>
    let playlistData = [];

    document.getElementById('fileInput').addEventListener('change', function(e) {
        const file = e.target.files[0];
        if (!file) return;

        const reader = new FileReader();
        reader.onload = function(e) {
            const content = e.target.result;
            parseM3U(content);
        };
        reader.readAsText(file);
    });

    function parseM3U(data) {
        const lines = data.split('\n');
        playlistData = [];
        let currentItem = null;

        lines.forEach(line => {
            line = line.trim();
            if (line.startsWith('#EXTINF:')) {
                currentItem = { info: line, url: '' };
            } else if (line && !line.startsWith('#')) {
                if (currentItem) {
                    currentItem.url = line;
                    playlistData.push(currentItem);
                    currentItem = null;
                }
            }
        });
        renderList();
    }

    function renderList() {
        const listDiv = document.getElementById('playlist-items');
        listDiv.innerHTML = '';
        playlistData.forEach((item, index) => {
            const div = document.createElement('div');
            div.className = 'item';
            div.innerHTML = `
                <input type="text" value="${item.info}" onchange="updateInfo(${index}, this.value)">
                <input type="text" value="${item.url}" onchange="updateUrl(${index}, this.value)">
                <button class="remove-btn" onclick="removeItem(${index})">Sil</button>
            `;
            listDiv.appendChild(div);
        });
    }

    function updateInfo(index, value) { playlistData[index].info = value; }
    function updateUrl(index, value) { playlistData[index].url = value; }
    function removeItem(index) {
        playlistData.splice(index, 1);
        renderList();
    }

    function downloadM3U() {
        let content = "#EXTM3U\n";
        playlistData.forEach(item => {
            content += item.info + "\n" + item.url + "\n";
        });
        const blob = new Blob([content], { type: 'text/plain' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = 'edited_playlist.m3u';
        a.click();
    }
</script>

</body>
</html>

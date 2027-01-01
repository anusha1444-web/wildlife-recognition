# wildlife-recognition
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Wildlife Species Recognition</title>
  <link rel="stylesheet" href="style.css">
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs"></script>
  <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image"></script>
</head>
<body>
  <div class="container">
    <h1>🦁 Wildlife Species Recognition</h1>
    <p>Upload an image to identify the species. This project supports <strong>SDG 15: Life on Land</strong>.</p>

    <input type="file" id="upload" accept="image/*" />
    <div id="preview"></div>

    <!-- Loading animation -->
    <div id="loading" class="hidden">
      <div class="loader"></div>
      <p>Loading model... please wait</p>
    </div>

    <div id="result"></div>
  </div>

  <footer>
    <p>Created by Sudhakar | Class XII CBSE AI Capstone Project</p>
  </footer>

  <script>
    const URL = "./"; // folder where model.json is stored
    let model, maxPredictions;

    // Species info dictionary
    const speciesInfo = {
      "Tiger": "Endangered species. Found in India and Southeast Asia. Threatened by poaching and habitat loss.",
      "Elephant": "Vulnerable species. Important for ecosystems. Threatened by ivory trade and deforestation.",
      "Deer": "Common species. Plays a role in forest balance. Threatened by hunting in some regions.",
      "Peacock": "National bird of India. Known for vibrant feathers. Protected under Indian Wildlife Act."
    };

    async function init() {
      document.getElementById("loading").classList.remove("hidden");
      const modelURL = URL + "model.json";
      const metadataURL = URL + "metadata.json";
      model = await tmImage.load(modelURL, metadataURL);
      maxPredictions = model.getTotalClasses();
      document.getElementById("loading").classList.add("hidden");
    }

    document.getElementById("upload").addEventListener("change", async function(event) {
      const image = document.createElement("img");
      image.src = URL.createObjectURL(event.target.files[0]);
      image.classList.add("preview-img");
      document.getElementById("preview").innerHTML = "";
      document.getElementById("preview").appendChild(image);

      await init();
      const prediction = await model.predict(image);

      // Show prediction results
      let resultHTML = prediction
        .map(p => `<strong>${p.className}</strong>: ${(p.probability * 100).toFixed(2)}%`)
        .join("<br>");

      // Add species info if available
      const topPrediction = prediction.reduce((a, b) => a.probability > b.probability ? a : b);
      if (speciesInfo[topPrediction.className]) {
        resultHTML += `<br><br><em>Info: ${speciesInfo[topPrediction.className]}</em>`;
      }

      document.getElementById("result").innerHTML = resultHTML;
    });
  </script>
</body>
</html>

<link rel="stylesheet" href="style.css">
body {
  font-family: Arial, sans-serif;
  background: linear-gradient(to right, #e0f7fa, #ffffff);
  text-align: center;
  margin: 0;
  padding: 0;
}

.container {
  background: #ffffffcc;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
  max-width: 700px;
  margin: 50px auto;
}

h1 {
  color: #00695c;
  margin-bottom: 10px;
}

p {
  color: #004d40;
}

#upload {
  margin: 20px;
  padding: 10px;
  border: 2px solid #00695c;
  border-radius: 5px;
  cursor: pointer;
}

.preview-img {
  max-width: 300px;
  margin-top: 20px;
  border-radius: 10px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

#result {
  margin-top: 20px;
  font-size: 18px;
  color: #004d40;
}

/* Loading animation */
.hidden {
  display: none;
}

.loader {
  border: 6px solid #f3f3f3;
  border-top: 6px solid #00695c;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  margin: auto;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

footer {
  margin-top: 40px;
  padding: 10px;
  background: #00695c;
  color: white;
}

(function () {
      // Base unit: Square Meter (m²)
      const factorToSqM = {
        sqm: 1,
        hectare: 10000,
        sqkm: 1000000,
        acre: 4046.8564224,
        sqmi: 2589988.110336,
        sqyd: 0.83612736,
        sqft: 0.09290304,
        sqin: 0.00064516,
        gunta: 101.17141056,
        cent: 40.468564224
      };

      const unitMeta = {
        sqm: { label: "Square Meter (m²)", short: "m²" },
        hectare: { label: "Hectare (ha)", short: "ha" },
        sqkm: { label: "Square Kilometer (km²)", short: "km²" },
        acre: { label: "Acre (ac)", short: "Acres" },
        sqmi: { label: "Square Mile (mi²)", short: "mi²" },
        sqyd: { label: "Square Yard (yd²)", short: "yd²" },
        sqft: { label: "Square Foot (ft²)", short: "ft²" },
        sqin: { label: "Square Inch (in²)", short: "in²" },
        gunta: { label: "Gunta", short: "Guntas" },
        cent: { label: "Cent", short: "Cents" }
      };

      const orderedKeys = [
        "sqm", "hectare", "sqkm",
        "acre", "sqmi", "sqyd", "sqft", "sqin",
        "gunta", "cent"
      ];

      const valInput = document.getElementById("wlaValue");
      const fromSelect = document.getElementById("wlaFromUnit");
      const highlightSelect = document.getElementById("wlaHighlightUnit");
      const calcBtn = document.getElementById("wlaCalcBtn");
      const captionEl = document.getElementById("wlaCaption");
      const mainValEl = document.getElementById("wlaMainVal");
      const subValEl = document.getElementById("wlaSubVal");
      const breakdownEl = document.getElementById("wlaBreakdown");

      function fmt(num) {
        if (!isFinite(num)) return "0";
        if (num !== 0 && Math.abs(num) < 0.000001) {
          return num.toExponential(4);
        }
        return Number(num.toFixed(6)).toLocaleString("en-US", {
          maximumFractionDigits: 6
        });
      }

      function render() {
        const raw = parseFloat(valInput.value);
        const fromKey = fromSelect.value;
        const hiKey = highlightSelect.value;

        if (isNaN(raw) || raw < 0) {
          captionEl.textContent = "Input Notice:";
          mainValEl.textContent = "Invalid Value";
          subValEl.textContent = "Please enter 0 or a positive number";
          breakdownEl.innerHTML = "";
          return;
        }

        const totalSqM = raw * factorToSqM[fromKey];
        const hiConverted = totalSqM / factorToSqM[hiKey];

        captionEl.textContent = "Converted Area (" + unitMeta[hiKey].label + "):";
        mainValEl.textContent = fmt(hiConverted) + " " + unitMeta[hiKey].short;
        subValEl.textContent = "From: " + fmt(raw) + " " + unitMeta[fromKey].label;

        let rowsHtml = "";
        for (const key of orderedKeys) {
          const v = totalSqM / factorToSqM[key];
          rowsHtml +=
            '<div class="wla-row">' +
              '<span class="wla-row-label">' + unitMeta[key].label + '</span>' +
              '<span class="wla-row-val">' + fmt(v) + '</span>' +
            '</div>';
        }
        breakdownEl.innerHTML = rowsHtml;
      }

      valInput.addEventListener("input", render);
      fromSelect.addEventListener("change", render);
      highlightSelect.addEventListener("change", render);
      calcBtn.addEventListener("click", render);

      render();
    })();

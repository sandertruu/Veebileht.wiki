# **Pisut koodist**

## **HTML**
_Oleme enamasti kasutanud HTML-i ning väga keerukaid lahendusi seal ei esine._
_Siia lisame ka väikese koodijupi, mis kajastab teksti ja pilti iga saidi kohta:_
`        <div id="placeholder.ee" class="dropdown-sisu">`
`            <div class="row">`
`                <div class="column-pilt">`
`                    <a href="https://www.placeholder.ee/" target="_blank">`
`                        <img src="images/placeholder.png">`
`                    </a>`
`                </div>`
`                <div class="column-tekst">`
`                    PLACEHOLDER TEXT`
`                    <h2></h2>`
`                    <strong>OHUD: PLACEHOLDER TEXT</strong>`
`                </div>`
`            </div>`
`        </div>
`    </div>`

## **CSS**
_Muidugi on kujundamiseks kasutatud CSS-i. Selleks on HTML-i lisatud classid, kuna sarnaseid koodijuppe on palju. Omakorda on classile viidatud CSS failis._
_Nii oleme kujundanud oma veebilehe ning lisame ka väikese koodijupi, mis kajastab kujunduse implementeerimist:_
* _Näiteks eelmisest koodijupist on meil class="dropdown-sisu" - sellele vastav kujundus on järgmine:
`.dropdown-sisu {
  display: none;
  position: absolute;
  background-color: var(--sisu-tausta-värv);
  font-size: var(--font-size);
  max-width: var(--kasti-laius);
  max-height: var(--dropdown-kõrgus);
  box-shadow: 0px 8px 16px 0px rgba(0,0,0,0.2);
  z-index: 1;
  border-bottom-left-radius: 5px;
  border-bottom-right-radius: 5px;
}`

## **JavaScript**
_Et veebileht väga kohmakas ja lõpmatusse keritav ei oleks, oleme lisanud väikese osa JavaScripti, et info saidi kohta avaneks klikkides vastava saidi logo peale._
_Lisame siia JavaScripti jupi, milleks on siis on click meetod, mis kujab vajutusel mujal koodis mainitud dropdown sisu:_
`function show_dropdown(id) { 
  document.getElementById(id).classList.toggle("show");
  }`
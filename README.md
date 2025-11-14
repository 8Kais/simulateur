<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simulateur de flotte — Partage & Remboursement</title>
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial;max-width:1100px;margin:24px auto;padding:0 16px;color:#111}
    h1{font-size:20px}
    .row{display:flex;gap:12px;align-items:center}
    input,select,button,textarea{padding:6px;border:1px solid #ddd;border-radius:6px}
    .card{border:1px solid #eee;padding:12px;border-radius:8px;margin:12px 0;background:#fafafa}
    table{width:100%;border-collapse:collapse}
    th,td{border:1px solid #eee;padding:6px;text-align:right}
    th{text-align:left}
    .muted{color:#666;font-size:13px}
    .small{font-size:13px}
    .flex{display:flex;gap:8px}
    .grow{flex:1}
    .attacker{background:#fff7e6}
  </style>
</head>
<body>
  <h1>Simulateur de partage de butin — remboursement des pertes</h1>
  <p class="muted">Entrez les attaquants, leurs flottes (unités initiales & pertes), puis le butin total pris au combat. Le simulateur rembourse d'abord le coût des pertes, puis divise le reste du butin entre les attaquants.</p>

  <div class="card">
    <div class="row">
      <label for="loot">Butin total récupéré (métal + cristal) :</label>
      <input id="loot" type="number" value="100000" />
      <button id="addAtt" type="button">Ajouter un attaquant</button>
      <button id="compute" type="button">Calculer partage</button>
    </div>
    <p class="small muted">Astuce : vous pouvez ajuster les coûts des vaisseaux ci-dessous si vous voulez des valeurs différentes.</p>
  </div>

  <div id="attackers"></div>

  <div class="card">
    <h3>Table de coût des vaisseaux (métal + cristal)</h3>
    <table>
      <thead><tr><th>Vaisseau</th><th>Coût unitaire</th></tr></thead>
      <tbody id="costTable"></tbody>
    </table>
  </div>

  <div class="card">
    <h3>Résultats</h3>
    <div id="results"></div>
  </div>

  <script>
    // Définitions par défaut (coûts approximatifs: métal + cristal)
    const shipTypes = {
      'Chasseur Léger': 3000,
      'Chasseur Lourd': 6000,
      'Croiseur': 20000,
      'Vaisseau de Bataille': 45000,
      'Colony Ship': 10000,
      'Recycler': 10000,
      'Sonde d\'Espionnage': 1000,
      'Bombardier': 50000,
      'Destructeur': 60000,
      'Étoile de la Mort': 50000000
    };

    // DOM refs
    const attackersDiv = document.getElementById('attackers');
    const addAttBtn = document.getElementById('addAtt');
    const computeBtn = document.getElementById('compute');
    const lootInput = document.getElementById('loot');
    const costTableBody = document.getElementById('costTable');
    const resultsDiv = document.getElementById('results');

    // Init cost table
    function renderCostTable(){
      costTableBody.innerHTML = '';
      for(const [name,cost] of Object.entries(shipTypes)){
        const tr = document.createElement('tr');
        tr.innerHTML = `<td style='text-align:left'>${name}</td><td><input class='costInput' data-name='${name}' value='${cost}'/></td>`;
        costTableBody.appendChild(tr);
      }
      // attach listeners to update costs
      document.querySelectorAll('.costInput').forEach(inp=>{
        inp.addEventListener('change',e=>{
          const n = e.target.dataset.name; shipTypes[n]=Number(e.target.value)||0;
        })
      })
    }

    let attackerCount = 0;

    function addAttacker(name){
      attackerCount++;
      const id = 'att'+attackerCount;
      const div = document.createElement('div');
      div.className = 'card attacker';
      div.id = id;
      div.innerHTML = `
        <div style='display:flex;justify-content:space-between;align-items:center'>
          <strong>Attaquant ${attackerCount}</strong>
          <div class='flex'><button class='remove'>Supprimer</button></div>
        </div>
        <div style='margin-top:8px'>
          <label>Nom: <input class='name' value='${name||('Joueur'+attackerCount)}' /></label>
        </div>
        <div style='margin-top:8px'>
          <table>
            <thead><tr><th style='text-align:left'>Vaisseau</th><th>Initial</th><th>Perdus</th></tr></thead>
            <tbody>
              ${Object.keys(shipTypes).map(t=>`<tr><td style='text-align:left'>${t}</td><td><input class='init' data-ship='${t}' value='0' /></td><td><input class='lost' data-ship='${t}' value='0' /></td></tr>`).join('')}
            </tbody>
          </table>
        </div>
      `;
      attackersDiv.appendChild(div);
      div.querySelector('.remove').addEventListener('click',()=>{div.remove();});
    }

    addAttBtn.addEventListener('click',()=>addAttacker());
    renderCostTable();

    // example initial attackers
    addAttacker('Alpha');
    addAttacker('Beta');

    function parseAttackers(){
      const list = [];
      document.querySelectorAll('#attackers .card.attacker').forEach(card=>{
        const name = card.querySelector('.name').value || 'Anonyme';
        const ships = {};
        const lost = {};
        card.querySelectorAll('input.init').forEach(i=>{ ships[i.dataset.ship]=Number(i.value)||0; });
        card.querySelectorAll('input.lost').forEach(i=>{ lost[i.dataset.ship]=Number(i.value)||0; });
        list.push({name,ships,lost});
      });
      return list;
    }

    // Calculs
    function compute(){
      // met à jour les coûts actuels depuis inputs (au cas où)
      document.querySelectorAll('.costInput').forEach(inp=>{ shipTypes[inp.dataset.name]=Number(inp.value)||0; });

      const attackers = parseAttackers();
      const totalLoot = Number(lootInput.value)||0;

      // calc coût pertes par attaquant
      attackers.forEach(att=>{
        let costLost = 0;
        for(const [ship,count] of Object.entries(att.lost)){
          const unitCost = shipTypes[ship] || 0;
          costLost += unitCost * (Number(count)||0);
        }
        att.costLost = costLost;
      });

      const totalReimbursementNeeded = attackers.reduce((s,a)=>s+a.costLost,0);

      // Si le butin est suffisant -> rembourser intégralement, sinon rembourser au prorata
      let reimbursements = [];
      if(totalLoot >= totalReimbursementNeeded){
        reimbursements = attackers.map(a=>a.costLost);
        var remainingLoot = totalLoot - totalReimbursementNeeded;
      } else {
        // rembourser proportionnellement selon coût de perte
        reimbursements = attackers.map(a => {
          if(totalReimbursementNeeded === 0) return 0;
          return Math.floor((a.costLost / totalReimbursementNeeded) * totalLoot);
        });
        // arrondis peuvent laisser un reste, on le mettra à 0 (tous consommés)
        var remainingLoot = totalLoot - reimbursements.reduce((s,v)=>s+v,0);
        if(remainingLoot<0) remainingLoot=0;
      }

      // Partage égal du reste entre attaquants
      const perAttackerShare = attackers.length? Math.floor(remainingLoot / attackers.length) : 0;
      const shares = attackers.map(()=>perAttackerShare);
      // reste dû aux arrondis
      let leftover = remainingLoot - perAttackerShare*attackers.length;

      // distribuer le leftover 1 par 1
      for(let i=0;i<attackers.length && leftover>0;i++){ shares[i]++; leftover--; }

      // Construire résultats
      const results = attackers.map((a,i)=>{
        const reimb = reimbursements[i]||0;
        const share = shares[i]||0;
        return {
          name: a.name,
          costLost: a.costLost,
          reimbursed: reimb,
          lootShare: share,
          totalGain: reimb + share
        }
      });

      // afficher
      renderResults({totalLoot,totalReimbursementNeeded,results,remainingLoot});
    }

    function renderResults({totalLoot,totalReimbursementNeeded,results,remainingLoot}){
      let html = `<p><strong>Butin total :</strong> ${totalLoot.toLocaleString()} &nbsp; | &nbsp; <strong>Remboursement demandé :</strong> ${totalReimbursementNeeded.toLocaleString()}</p>`;
      html += '<table><thead><tr><th>Joueur</th><th>Coût pertes</th><th>Remboursé</th><th>Partage</th><th>Total reçu</th></tr></thead><tbody>';
      for(const r of results){
        html += `<tr><td style='text-align:left'>${r.name}</td><td>${r.costLost.toLocaleString()}</td><td>${r.reimbursed.toLocaleString()}</td><td>${r.lootShare.toLocaleString()}</td><td><strong>${r.totalGain.toLocaleString()}</strong></td></tr>`;
      }
      html += '</tbody></table>';
      html += `<p class='muted small'>Butin restant après remboursements: ${remainingLoot.toLocaleString()}</p>`;
      resultsDiv.innerHTML = html;
    }

    computeBtn.addEventListener('click',compute);

  </script>
</body>
</html>

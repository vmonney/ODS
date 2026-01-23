# GOLD STANDARD - Dashboard Indicateurs Disparités
**Description :** : Exemple parfait pour l'initiation des valeurs avec ng-init et un dahsboard optimisé selon le DRY modèle. Ainsi que la gestion des onglets avec simple-tab 

<ods-dataset-context domain="opendata.fr.ch" context="indicateurs,
                                                      comparaison,
                                                      reference,
                                                      comptescommunaux,
                                                      comptesref,
                                                      comptescomp" indicateurs-dataset="18_02_indicateurs" indicateurs-domain="opendata.fr.ch"
                     indicateurs-parameters="{'disjunctive.commune':true}" comparaison-dataset="18_02_indicateurs"
                     comparaison-domain="opendata.fr.ch" comparaison-parameters="{'disjunctive.commune':true}"
                     reference-dataset="18_02_indicateurs" reference-domain="opendata.fr.ch"
                     reference-parameters="{'disjunctive.commune':true}" comptescommunaux-dataset="18_04_comptes_communaux"
                     comptescommunaux-domain="opendata.fr.ch" comptescommunaux-parameters="{'disjunctive.commune':true}"
                     comptesref-dataset="18_04_comptes_communaux" comptesref-domain="opendata.fr.ch"
                     comptesref-parameters="{'disjunctive.commune':true}" comptescomp-dataset="18_04_comptes_communaux"
                     comptescomp-domain="opendata.fr.ch" comptescomp-parameters="{'disjunctive.commune':true}" ng-init="
                                                                                                                        state = { 
                                                                                                                        'activeKey': 'txendettement' 
                                                                                                                        };
                                                                                                                        selected = {ref: ['Fribourg'], comp: []};
                                                                                                                        keys = [
                                                                                                                        'txendettement', 
                                                                                                                        'autofinancement', 
                                                                                                                        'ctxtcharge', 
                                                                                                                        'dettebrute', 
                                                                                                                        'investissement', 
                                                                                                                        'ctxtservicedette', 
                                                                                                                        'dettenette', 
                                                                                                                        'txautofinancement'
                                                                                                                        ];
                                                                                                                        config = {
                                                                                                                        'txendettement': {
                                                                                                                        'titre': 'Taux d’endettement net',
                                                                                                                        'stitrelegende': 'Engagements diminués du patrimoine financier en % des revenus fiscaux.',
                                                                                                                        'champ': 'Taux d’endettement net (%)',
                                                                                                                        'filter': 'Taux d’endettement net (%)',
                                                                                                                        'desc': 'Le taux d’endettement exprime la part des revenus fiscaux nécessaire à amortir la dette nette.',
                                                                                                                        'ranges': {'-0.01':'#559f5d','49.99':'#7eb973','99.99':'#a7d195', '149.99':'#cae5bc','199.99':'#ffe1cf','1000':'#ffbc9e'},
                                                                                                                        'rangemin':-20000,
                                                                                                                        'legend': [{'label': '< 0', 'color': '#559f5d'}, {'label': '0   → 49.9', 'color': '#7eb973'},{'label': '50  → 99.9', 'color': '#a7d195'},{'label': '100 → 149.9', 'color': '#cae5bc'},{'label': '150 → 199.9', 'color': '#ffe1cf'}, {'label': '>= 200', 'color': '#ffbc9e'}]
                                                                                                                        },
                                                                                                                        'autofinancement': {
                                                                                                                        'titre': 'Degré d’autofinancement',
                                                                                                                        'stitrelegende': 'Autofinancement (résultat structurel avant amortissement et financements spéciaux) en % des investissements nets.',
                                                                                                                        'champ': 'Degré d’autofinancement (%)',
                                                                                                                        'filter': 'Degré d’autofinancement (%)',
                                                                                                                        'desc': 'Le degré d’autofinancement renseigne sur la part des investissements qu’une collectivité publique peut financer par ses propres moyens. Cet indicateur varie en fonction de la situation conjoncturelle.',
                                                                                                                        'ranges': {'-0.1':'#ff926c','49.99':'#ffbc9e','79.99':'#ffe1cf','99.99':'#cae5bc','50000':'#a7d195'},
                                                                                                                        'rangemin':-20000,
                                                                                                                        'legend': [{'label': '>= 100', 'color': '#a7d195'},{'label': '80 → 99.9', 'color': '#cae5bc'},{'label': '50 → 79.9', 'color': '#ffe1cf'},{'label': '0  → 49.9', 'color': '#ffbc9e'},{'label': '< 0', 'color': '#ff926c'}]
                                                                                                                        },
                                                                                                                        'ctxtcharge': {
                                                                                                                        'titre': 'Part des charges d’intérêts',
                                                                                                                        'stitrelegende': 'Charges d’intérêts nets (intérêts passifs diminués des intérêts actifs) en % des revenus courants.',
                                                                                                                        'champ': 'Part des charges d’intérêts (%)',
                                                                                                                        'filter': 'Part des charges d’intérêts (%)',
                                                                                                                        'desc': 'Cet indicateur renseigne sur la part des revenus courants qui est consacrée au paiement des intérêts nets de la dette (déduction faite des intérêts actifs générés par les placements du patrimoine financier).',
                                                                                                                        'ranges': {'1.99':'#a7d195', '4.99':'#cae5bc', '7.99':'#ffe1cf', '15':'#ffbc9e'},
                                                                                                                        'rangemin':-10,
                                                                                                                        'legend': [{'label': '< 2', 'color': '#a7d195'},{'label': '2 → 4.9', 'color': '#cae5bc'},{'label': '5 → 7.9', 'color': '#ffe1cf'},{'label': '>= 8', 'color': '#ffbc9e'}]
                                                                                                                        },
                                                                                                                        'dettebrute': {
                                                                                                                        'titre': 'Dette brute par rapport aux revenus',
                                                                                                                        'stitrelegende': 'Dette brute en % par rapport aux revenus courants.',
                                                                                                                        'champ': 'Dette brute par rapport aux revenus (%)',
                                                                                                                        'filter': 'Dette brute par rapport aux revenus (%)',
                                                                                                                        'desc': 'La dette brute par rapport aux revenus renseigne sur l’importance de l’endettement. Il mesure en pourcent la part des revenus courants nécessaires à l’amortissement intégral de la dette brute.',
                                                                                                                        'ranges': {'49.9':'#a7d195','99.9':'#cae5bc','149.9':'#ffe1cf','199.9':'#ffbc9e','1000':'#ff926c'},
                                                                                                                        'rangemin':0,
                                                                                                                        'legend': [{'label': '< 50', 'color': '#a7d195'},{'label': '50  → 99.9', 'color': '#cae5bc'},{'label': '100 → 149.9', 'color': '#ffe1cf'},{'label': '150 → 199.9', 'color': '#ffbc9e'},{'label': '>= 200', 'color': '#ff926c'}]
                                                                                                                        },
                                                                                                                        'investissement': {
                                                                                                                        'titre': 'Proportion des investissements',
                                                                                                                        'stitrelegende': 'Investissements bruts en % des dépenses totales consolidées (charges de résultat + dépenses d’investissements).',
                                                                                                                        'champ': 'Proportion des investissements (%)',
                                                                                                                        'filter': 'Proportion des investissements (%)',
                                                                                                                        'desc': 'La proportion des investissements mesure l’activité au niveau des investissements réalisés et son effet sur l’endettement net.',
                                                                                                                        'ranges': {'9.99':'#f1f7fd','19.99':'#9bc2e9','29.99':'#3484d4','150':'#205a94'},
                                                                                                                        'rangemin':0,
                                                                                                                        'legend': [{'label': '>= 30', 'color': '#205a94'},{'label': '20 → 29.9', 'color': '#3484d4'},{'label': '10 → 19.9', 'color': '#9bc2e9'},{'label': '< 10', 'color': '#f1f7fd'}]
                                                                                                                        },
                                                                                                                        'ctxtservicedette': {
                                                                                                                        'titre': 'Part du service de la dette',
                                                                                                                        'stitrelegende': 'Service de la dette (charges financières relative aux dettes) en % des revenus courants.',
                                                                                                                        'champ': 'Part du service de la dette (%)',
                                                                                                                        'filter': 'Part du service de la dette (%)',
                                                                                                                        'desc': 'La part du service de la dette détermine la part des charges financières induites par les dettes contractées, à savoir les charges d’intérêts et d’amortissements, mesurée par rapport aux revenus.',
                                                                                                                        'ranges': {'4.9':'#a7d195','14.9':'#cae5bc','30.0':'#ffe1cf'},
                                                                                                                        'rangemin':-5,
                                                                                                                        'legend': [{'label': '< 5', 'color': '#a7d195'},{'label': '5 → 14.9', 'color': '#cae5bc'},{'label': '>= 15', 'color': '#ffe1cf'}]
                                                                                                                        },
                                                                                                                        'dettenette': {
                                                                                                                        'titre': 'Endettement net par habitant',
                                                                                                                        'stitrelegende': 'Engagements diminués du patrimoine financier divisés par le nombre d’habitants, en francs.',
                                                                                                                        'champ': 'Dette nette par habitant (CHF)',
                                                                                                                        'filter': 'Dette nette par habitant (CHF)',
                                                                                                                        'desc': 'L’endettement net par habitant est une donnée également utilisée pour apprécier le poids des investissements ayant nécessité le recours à l’emprunt. La qualité de cet indicateur dépend de l’évaluation correcte du patrimoine financier.',
                                                                                                                        'ranges': {'999':'#cae5bc','2999':'#ffe1cf','4999':'#ffbc9e','100000':'#ff926c'},
                                                                                                                        'rangemin':-500000,
                                                                                                                        'legend': [{'label': '< 1\'000', 'color': '#cae5bc'},{'label': '1\'000 → 2\'999', 'color': '#ffe1cf'},{'label': '3\'000 → 4\'999', 'color': '#ffbc9e'},{'label': '>= 5\'000', 'color': '#ff926c'}]
                                                                                                                        },
                                                                                                                        'txautofinancement': {
                                                                                                                        'titre': 'Taux d’autofinancement',
                                                                                                                        'stitrelegende': 'Autofinancement (résultat structurel avant amortissement et financements spéciaux) en % des revenus courants.',
                                                                                                                        'champ': 'Taux d’autofinancement (%)',
                                                                                                                        'filter': 'Taux d’autofinancement (%)',
                                                                                                                        'desc': 'Le taux d’autofinancement renseigne sur la proportion des revenus que la commune peut consacrer au financement de ses investissements. Il met en relation l’autofinancement (résultat structurel du compte de résultat) avec les revenus courants.',
                                                                                                                        'ranges': {'4.99':'#ffbc9e','9.99':'#ffe1cf','14.99':'#cae5bc','19.99':'#a7d195','1500':'#7eb973'},
                                                                                                                        'rangemin':-1500,
                                                                                                                        'legend': [{'label': '>= 20', 'color': '#7eb973'},{'label': '15 → 19.9', 'color': '#a7d195'},{'label': '10 → 14.9', 'color': '#cae5bc'},{'label': '5  → 9.9', 'color': '#ffe1cf'},{'label': '< 5', 'color': '#ffbc9e'}]
                                                                                                                        }
                                                                                                                        };
                                                                                                                        comptesKeys = [
                                                                                                                        'admin', 'securite', 'formation', 'culture', 'sante', 
                                                                                                                        'prevoyance', 'telecom', 'amenagement', 'economie'
                                                                                                                        ];
                                                                                                                        comptesConfig = {
                                                                                                                        'admin': { title: 'Administration générale', label: 'Charges de l’administration générale (%)', filter: 'Administration générale' },
                                                                                                                        'securite': { title: 'Ordre et sécurité publique, défense', label: 'Charges de l’ordre et sécurité publique (%)', filter: 'Ordre et sécurité publique, défense' },
                                                                                                                        'formation': { title: 'Formation', label: 'Charges de la formation (%)', filter: 'Formation' },
                                                                                                                        'culture': { title: 'Culture, sports et loisirs', label: 'Charges de la culture, sport et loisirs (%)', filter: 'Culture, sports et loisirs' },
                                                                                                                        'sante': { title: 'Santé', label: 'Charges de la santé (%)', filter: 'Santé' },
                                                                                                                        'prevoyance': { title: 'Prévoyance sociale', label: 'Charges de la prévoyance sociale (%)', filter: 'Prévoyance sociale' },
                                                                                                                        'telecom': { title: 'Trafic et télécommunications', label: 'Charges du trafic et télécommunications (%)', filter: 'Trafic et télécommunications' },
                                                                                                                        'amenagement': { title: 'Protection de l’environnement et aménagement du territoire', label: 'Charges de la protection de l’environnement (%)', filter: 'Protection de l’environnement et aménagement du territoire' },
                                                                                                                        'economie': { title: 'Economie publique', label: 'Charges de l’économie publique (%)', filter: 'Economie publique' }
                                                                                                                        };
                                                                                                                        transfertKeys = ['confederation', 'canton', 'transfertcommunes'
                                                                                                                        ];
                                                                                                                        transfertConfig = {
                                                                                                                        'confederation': { title: 'Charges de transfert nettes à la Confédération', label: 'Charges de transfert vers la Confédération (%)', filter: 'Charges de transfert nettes à la Confédération' },
                                                                                                                        'canton': { title: 'Charges de transfert nettes cantonales', label: 'Charges de transfert cantonales (%)', filter: 'Charges de transfert nettes cantonales' },
                                                                                                                        'transfertcommunes': { title: 'Charges de transfert nettes régionales et intercommunales', label: 'Charges de transfert intercommunales (%)', filter: 'Charges de transfert nettes régionales et intercommunales' }
                                                                                                                        };
                                                                                                                        ">

    <!-- Get Last year from data -->
    <div ods-adv-analysis="maxyear" ods-adv-analysis-context="indicateurs"
         ods-adv-analysis-select="max(year(annee)) as maxyear">
        {{ indicateurs.parameters['refine.annee'] = maxyear[0].maxyear;""}}
        {{ comparaison.parameters['refine.annee'] = maxyear[0].maxyear; "" }}
        {{ reference.parameters['refine.annee'] = maxyear[0].maxyear; "" }}
        <ods-adv-analysis ods-adv-analysis="listCommunes" ods-adv-analysis-context="indicateurs"
                          ods-adv-analysis-group-by="commune" ods-adv-analysis-order-by="commune ASC">



            {{ indicateurs.parameters['refine.indicateur'] = config[state.activeKey].filter ; "" }}

            <!-- Titre du Tableau de bord -->
            <div class="title">
                <h1><strong>Indicateurs financiers</strong></h1>
            </div>
            <div class="container-fluid">
                <ods-simple-tabs class="tab-horizontal">

                    <!-- Onglet Map -->
                    <ods-simple-tab label="Indicateurs MCH2 : carte">
                        <div class="ods-box">
                            <div class="row">
                                <div class="col-md-12">
                                    <h4 class="sous-titre-graphique">Ce jeu de données cartographie les indicateurs financiers harmonisés (MCH2) par commune calculés sur la base des comptes annuels de résultat, des investissements et du bilan, pour l’année {{ maxyear[0].maxyear }}. La Conférence des autorités cantonales de surveillance des finances communales (CACSFC) a défini un certain nombre d’indicateurs (ratios) pour apprécier la situation financière des communes. Ces indicateurs sont en principe calculés par les diverses collectivités et la Conférence dresse chaque année une récapitulation comparative des résultats communaux moyens relevés dans les différents cantons suisses.</h4>
                                    <br />
                                    <h4 class="sous-titre-graphique">Les valeurs en vert indiquent des indicateurs financiers favorables et acceptables, les indicateurs en rouge dénotent une situation difficile qui pourrait devenir problématique à terme. Les cartes monocolores en bleu signifient que les résultats de l’indicateur ne sont pas qualifiés.</h4>
                                    <div class="tabs buttons-grid-container">

                                        <!-- Selecteurs indicateurs -->

                                        <button ng-repeat="key in keys" class="btnterritoire" ng-click="state.activeKey = key"
                                                ng-class="{'active': state.activeKey == key}">
                                            {{ config[key].titre }}
                                        </button>
                                    </div>
                                    <div class="col-sm-9">
                                        <!-- Empty col pour déplacer le bouton télécharger les données à droite -->
                                    </div>
                                    <div class="col-sm-3">
                                        <div class="column-button">
                                            <a href="https://opendata.fr.ch/explore/dataset/18_02_indicateurs/table/?disjunctive.commune&disjunctive.indicateur"
                                               class="btn" target="_blank">
                                                Télécharger les données
                                            </a>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col-md-9">

                                            <!-- Carte  -->

                                            <ods-map ng-repeat="currentKey in [state.activeKey]" class="carte" no-refit="true"
                                                     scroll-wheel-zoom="false" display-control="false" basemap="jawg.light" search-box="true"
                                                     toolbar-fullscreen="true" toolbar-geolocation="true" style="height: 620px">
                                                <ods-map-layer-group>
                                                    <ods-map-layer context="indicateurs" color-numeric-ranges="config[currentKey].ranges"
                                                                   color-by-field="valeur" color-numeric-range-min="config[currentKey].rangemin"
                                                                   picto="ods-circle" show-marker="true" display="choropleth" shape-opacity="1"
                                                                   point-opacity="1" border-color="#000000" border-opacity="1" border-size="1"
                                                                   border-pattern="solid" caption="false" caption-picto-color="#E5E5E5"
                                                                   title="{{ config[currentKey].titre }}" description="{{ config[currentKey].desc }}" size="4">
                                                    </ods-map-layer>
                                                </ods-map-layer-group>
                                            </ods-map>
                                        </div>

                                        <!-- Légende Carte  -->

                                        <div class="col-md-3">
                                            <h3>{{ config[state.activeKey].titre }}</h3>
                                            <h5 class="stitrelegende">{{ config[state.activeKey].stitrelegende }}</h5>
                                            <h5>{{ config[state.activeKey].desc }}</h5>
                                            <div class="legend">
                                                <div class="legend-item" ng-repeat="item in config[state.activeKey].legend">
                                                    <div class="color-box" ng-style="{'background-color': item.color}">
                                                    </div>
                                                    <span style="white-space: pre; font-family: monospace;">{{ item.label }}</span>
                                                </div>
                                            </div>

                                            <ods-adv-analysis ods-adv-analysis="analyse" ods-adv-analysis-context="indicateurs"
                                                              ods-adv-analysis-select="avg(moyennefr) as moyenne, median(valeur) as mediane, unite as unite">

                                                <div style="margin-top: 20px;">
                                                    <h5>Moyenne des communes : <strong>{{ analyse[0].moyenne | number:1 }} {{
                                                        analyse[0].unite
                                                        }}</strong>
                                                        <br />
                                                        Médiane des communes : <strong>{{ analyse[0].mediane | number:1 }} {{
                                                        analyse[0].unite
                                                        }}</strong>
                                                    </h5>
                                                </div>
                                            </ods-adv-analysis>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </ods-simple-tab>
                    <ods-simple-tab label="Indicateurs MCH2 : comparaison intercommunale"> <!-- keep-content="true" quicker, but with bars at the end--> 
                        <!-- Onglet Comparaison -->
                        <div class="ods-box">
                            <div class="row">
                                <div class="filters-container">
                                    <div class="filter-group">
                                        <!-- Filtre pour commune de référence -->
                                        <h4
                                            style="color: #d9534f; font-weight: bold; margin-bottom: 5px; text-transform: uppercase; font-size: 0.9rem;">
                                            <i class="fa fa-map-marker" aria-hidden="true"></i> Commune de référence
                                        </h4>
                                        <div class="ods-select">
                                            <ods-select options="listCommunes" selected-values="selected.ref" label-modifier="commune"
                                                        value-modifier="commune" placeholder="Commune de référence" multiple="false"
                                                        on-change="listComparaison = (listCommunes | filter:{commune: '!' + selected.ref[0]}); selected.comp = []">
                                                >
                                            </ods-select>
                                            {{reference.parameters['refine.commune'] = selected.ref[0];""}}
                                            {{comparaison.parameters['exclude.commune'] = selected.ref[0];""}}
                                        </div>
                                    </div>
                                    <!-- Filtre pour communes de comparaison -->
                                    <div class="filter-group">
                                        <h4
                                            style="color: #1f77b4; font-weight: bold; margin-bottom: 5px; text-transform: uppercase; font-size: 0.9rem;">
                                            <i class="fa fa-bar-chart" aria-hidden="true"></i> Communes à comparer
                                        </h4>
                                        <div class="ods-select">
                                            <ods-select options="listComparaison || listCommunes" selected-values="selected.comp"
                                                        label-modifier="commune" value-modifier="commune" placeholder="Communes à comparer"
                                                        multiple="true">
                                            </ods-select>
                                            {{comparaison.parameters['refine.commune'] = selected.comp;""}}
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <div class="row">
                                <div class="col-md-6" ng-repeat="key in keys">
                                    {{reference.parameters['refine.indicateur'] =
                                    comparaison.parameters['refine.indicateur'] =
                                    config[key].filter;""}}
                                    <div class="graph-card">
                                        <h3>{{ config[key].titre }}</h3>

                                        <ods-chart display-legend="false" label-x="" single-y-axis="true"
                                                   single-y-axis-label="{{ config[key].champ }}" class="no-bg">

                                            <!-- Commune de référence (rouge) -->
                                            <ods-chart-query context="reference" field-x="commune" maxpoints="1" sort="y">
                                                <ods-chart-serie expression-y="valeur" chart-type="column" function-y="QUANTILES"
                                                                 color="#d9534f" subseries="true" subsets="50" label-y="{{ config[key].champ }}">
                                                </ods-chart-serie>
                                            </ods-chart-query>
                                            <!-- Communes Comparaison -->
                                            <ods-chart-query context="comparaison" field-x="commune"
                                                             maxpoints="25" sort="y">
                                                <ods-chart-serie expression-y="valeur" chart-type="column" function-y="QUANTILES"
                                                                 color="#1f77b4" subseries="true" subsets="50" label-y="{{ config[key].champ }}">
                                                </ods-chart-serie>
                                            </ods-chart-query>
                                        </ods-chart>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </ods-simple-tab>
                    <!-- Onglet Comptes Communaux -->
                    <ods-simple-tab label="Comptes communaux : comparaison intercommunale" keep-content="true">

                        <div ods-adv-analysis="maxyearcomptes" ods-adv-analysis-context="comptescommunaux"
                             ods-adv-analysis-select="max(year(annee)) as maxyearcomptes">
                            {{ comptescommunaux.parameters['refine.annee'] = maxyearcomptes[0].maxyearcomptes;""}}
                            {{ comptesref.parameters['refine.annee'] = maxyearcomptes[0].maxyearcomptes;""}}
                            {{ comptescomp.parameters['refine.annee'] = maxyearcomptes[0].maxyearcomptes;""}}

                            <div class="ods-box">
                                <div class="row">
                                    <div class="filters-container">
                                        <div class="filter-group">
                                            <!-- Filtre pour commune de référence -->
                                            <h4
                                                style="color: #d9534f; font-weight: bold; margin-bottom: 5px; text-transform: uppercase; font-size: 0.9rem;">
                                                <i class="fa fa-map-marker" aria-hidden="true"></i> Commune de référence
                                            </h4>
                                            <div class="ods-select">
                                                <ods-select options="listCommunes" selected-values="selected.ref" label-modifier="commune"
                                                            value-modifier="commune" placeholder="Commune de référence"
                                                            multiple="false"
                                                            on-change="listComparaison = (listCommunes | filter:{commune: '!' + selected.ref[0]}); selected.comp = []">
                                                    >
                                                </ods-select>
                                                {{comptesref.parameters['refine.commune'] = selected.ref[0];""}}
                                                {{comptescomp.parameters['exclude.commune'] = selected.ref[0];""}}
                                            </div>
                                        </div>
                                        <!-- Filtre pour communes de comparaison -->
                                        <div class="filter-group">
                                            <h4
                                                style="color: #1f77b4; font-weight: bold; margin-bottom: 5px; text-transform: uppercase; font-size: 0.9rem;">
                                                <i class="fa fa-bar-chart" aria-hidden="true"></i> Communes à comparer
                                            </h4>
                                            <div class="ods-select">
                                                <ods-select options="listComparaison || listCommunes" selected-values="selected.comp"
                                                            label-modifier="commune" value-modifier="commune"
                                                            placeholder="Communes à comparer" multiple="true">
                                                </ods-select>
                                                {{comptescomp.parameters['refine.commune'] = selected.comp;""}}
                                            </div>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="column-button-comparaison">
                                            <a href="https://opendata.fr.ch/explore/dataset/18_04_comptes_communaux/table/?disjunctive.commune&disjunctive.district&disjunctive.theme&disjunctive.categorie"
                                               class="btn" target="_blank">
                                                Télécharger les données
                                            </a>
                                        </div>
                                        <h4 class="titre-comptes">Charges par fonction</h4>
                                        <h4 class="entete-comptes">Parallèlement à la classification par nature, le plan comptable MCH2 prévoit une classification des revenus et des charges par fonction, pour l’année {{maxyearcomptes[0].maxyearcomptes}}. Il s’agit d’une vision analytique de la comptabilité, attribuant chaque mouvement à une des 10 fonctions communales. Les recettes fiscales étant attribuées en totalité à la fonction des finances et impôts, celle-ci est la seule fonction présentant un résultat positif alors que les neuf autres fonctions représentées ici sont essentiellement génératrices de charges pour les communes.</h4>
                                    </div>
                                    <div class="row">
                                        <div class="col-md-4" ng-repeat="key in comptesKeys">
                                            {{comptesref.parameters['refine.categorie'] =
                                            comptescomp.parameters['refine.categorie'] =
                                            comptesConfig[key].filter;""}}
                                            <div class="graph-card-comptes">
                                                <h3>{{ comptesConfig[key].title }}</h3>
                                                <ods-chart display-legend="false" label-x="" single-y-axis="true"
                                                           single-y-axis-label="{{ comptesConfig[key].label }}" class="no-bg" min="0" max="60" step="10">

                                                    <!-- Commune de référence (rouge) -->
                                                    <ods-chart-query context="comptesref" field-x="commune" maxpoints="1"
                                                                     sort="y">
                                                        <ods-chart-serie expression-y="part" chart-type="column" function-y="QUANTILES"
                                                                         color="#d9534f" subseries="true" subsets="50" label-y="{{ comptesConfig[key].label }}">
                                                        </ods-chart-serie>
                                                    </ods-chart-query>
                                                    <!-- Communes Comparaison -->
                                                    <ods-chart-query context="comptescomp" field-x="commune"
                                                                     maxpoints="25" sort="y">
                                                        <ods-chart-serie expression-y="part" chart-type="column" function-y="QUANTILES"
                                                                         color="#1f77b4" subseries="true" subsets="50" label-y="{{ comptesConfig[key].label }}">
                                                        </ods-chart-serie>
                                                    </ods-chart-query>
                                                </ods-chart>
                                                <ods-adv-analysis ods-adv-analysis="analyse" ods-adv-analysis-context="comptescommunaux"
                                                                  ods-adv-analysis-select="avg(moyenne_fribourg) as moyenne"
                                                                  ods-adv-analysis-where="categorie = '{{ comptesConfig[key].filter }}'">
                                                    <h3 class="moyennefr">Moyenne des communes : {{ analyse[0].moyenne | number:2 }} %</h3>
                                                </ods-adv-analysis>
                                            </div>
                                        </div>
                                    </div>
                                    <span class="line"></span>
                                    <h4 class="titre-comptes">Part des charges de transfert</h4>
                                    <h4 class="entete-comptes">
                                        Les charges de transfert correspondent aux participations des communes à d’autres collectivités publiques : Confédération, canton, communes, associations de communes, etc. Dans leur grande majorité, elles ne dépendent pas de décisions des autorités communales. Un grand nombre de charges liées ne laissent certes pas de marge de manœuvre aux communes à court terme, mais ce sont bien les décisions prises de manière autonome par celles-ci qui les engendrent. <br />

                                        En {{maxyearcomptes[0].maxyearcomptes}}, les charges de transfert représentent 50,28% des charges totales des communes, pour un montant de CHF 896,4 millions. Elles sont composées principalement de dédommagements à d’autres collectivités publiques, à hauteur de CHF 523,6 millions et de subventions versées à des collectivités et à des tiers pour CHF 294,5 millions. Le solde est composé notamment de subventions locales et de la contribution des communes à l’instrument des ressources de la péréquation financière intercommunale.
                                    </h4>
                                    <div class="row">
                                        <div class="col-md-4" ng-repeat="key in transfertKeys">
                                            {{comptesref.parameters['refine.categorie'] =
                                            comptescomp.parameters['refine.categorie'] =
                                            transfertConfig[key].filter;""}}
                                            <div class="graph-card-comptes">
                                                <h3>{{ transfertConfig[key].title }}</h3>
                                                <ods-chart display-legend="false" label-x="" single-y-axis="true"
                                                           single-y-axis-label="{{ transfertConfig[key].label }}" class="no-bg" min="0" max="100"
                                                           step="10">
                                                    <!-- Communes Comparaison -->
                                                    <ods-chart-query context="comptescomp" field-x="commune" sort="y"
                                                                     maxpoints="25">
                                                        <ods-chart-serie expression-y="part" chart-type="column" function-y="QUANTILES"
                                                                         color="#1f77b4" subseries="true" subsets="50" label-y="{{ transfertConfig[key].label }}">
                                                        </ods-chart-serie>
                                                    </ods-chart-query>
                                                    <!-- Commune de référence (rouge) -->
                                                    <ods-chart-query context="comptesref" field-x="commune" maxpoints="1"
                                                                     sort="y">
                                                        <ods-chart-serie expression-y="part" chart-type="column" function-y="QUANTILES"
                                                                         color="#d9534f" subseries="true" subsets="50" label-y="{{ transfertConfig[key].label }}">
                                                        </ods-chart-serie>
                                                    </ods-chart-query>
                                                </ods-chart>
                                                <ods-adv-analysis ods-adv-analysis="analyse" ods-adv-analysis-context="comptescommunaux"
                                                                  ods-adv-analysis-select="avg(moyenne_fribourg) as moyenne"
                                                                  ods-adv-analysis-where="categorie = '{{ transfertConfig[key].filter }}'">
                                                    <h3 class="moyennefr">Moyenne des communes : {{ analyse[0].moyenne | number:2 }} %</h3>
                                                </ods-adv-analysis>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </ods-simple-tab>
                </ods-simple-tabs>
            </div>
        </ods-adv-analysis>
    </div>
</ods-dataset-context>
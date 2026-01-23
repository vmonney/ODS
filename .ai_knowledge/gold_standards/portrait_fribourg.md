# GOLD STANDARD - Dashboard Indicateurs Disparités
**Description :** : Exemple parfait ppur un dashboard simples avec plusieurs onglets et visualisations ainsi que pour la création d'une pyramide des âges.


<!-- Conteneur principal de l'application AngularJS utilisant la librairie ODS Widgets -->
<div ng-app="ods-widgets">
    <!-- Définition des sources de données et des paramètres pour les requêtes -->
    <ods-dataset-context domain="opendata.fr.ch"
                         context="population, 
                                  emplois,
                                  emploislatest,
                                  logementslatest,
                                  logementsyearly,
                                  vacants,
                                  education,
                                  educationlatest,
                                  educationecolelatest,
                                  ctxdistricts, 
                                  ctxcommunes"
                         population-dataset="01_02_age_5_sex_natio"
                         emplois-dataset="06_02_etablissements_emplois_branches"
                         emploislatest-dataset="06_02_etablissements_emplois_branches"                         
                         logementslatest-dataset="09_03_parc_log_selon_categorie_batiment_et_nbre_pieces_des_2010"
                         logementsyearly-dataset="09_03_parc_log_selon_categorie_batiment_et_nbre_pieces_des_2010"
                         vacants-dataset="09_03_log_vacants_taux_des_1975"
                         education-dataset="15_02_eleves_lieu_domicile"
                         educationlatest-dataset="15_02_eleves_lieu_domicile"
                         educationecolelatest-dataset="15_02_eleves_lieu_ecole"

                         educationlatest-parameters="{'refine.canton_domicile':'Fribourg / Freiburg'}"
                         educationecolelatest-parameters="{'refine.canton_ecole':'Fribourg / Freiburg'}"
                         education-parameters="{'refine.canton_domicile':'Fribourg / Freiburg'}"

                         ctxdistricts-dataset="01_02_age_5_sex_natio"
                         ctxcommunes-dataset="01_02_age_5_sex_natio"

                         ng-init="values = {};
                                  selected = {}">

        <!-- Liste des districts et communes pour les filtres, initialisation des données pour les filtres -->
        <div ods-adv-analysis="districts"
             ods-adv-analysis-context="ctxdistricts"
             ods-adv-analysis-select="count(*)"
             ods-adv-analysis-group-by="district_id,district"
             ods-adv-analysis-order-by="district"
             ods-adv-analysis-limit="10">
            <!-- Assignation des districts récupérés au modèle de vue 'values' -->
            {{ values.districts = districts; ""}}
        </div>
        <div ods-adv-analysis="communes"
             ods-adv-analysis-context="ctxcommunes"
             ods-adv-analysis-select="count(*)"
             ods-adv-analysis-group-by="commune_id,commune"
             ods-adv-analysis-order-by="commune"
             ods-adv-analysis-limit="150">
            <!-- Assignation des communes récupérées au modèle de vue 'values' -->
            {{ values.communes = communes; "" }}
        </div>

        <!-- Titre du Tableau de bord -->
        <div class="title">
            <h1>
                <strong>Portrait du canton de Fribourg</strong>
            </h1> 
        </div>

        <!-- Sélecteur d'onglets-->
        <div ng-init="tabselector = 'canton'">
            <div class="tabs">
                <!-- Les onglets permettent de changer la vue affichée en modifiant la variable 'tabselector' -->
                <a class="tab" ng-click="tabselector = 'canton'; selected = {}" ng-class="{'activetab' : tabselector == 'canton'}">Canton</a>
                <a class="tab" ng-click="tabselector = 'districts'; selected = {}" ng-class="{'activetab' : tabselector == 'districts'}">Districts</a>
                <a class="tab" ng-click="tabselector = 'communes'; selected = {}" ng-class="{'activetab' : tabselector == 'communes'}">Communes</a>
            </div>

            <!-- Contenu des onglets -->
            <div class="ods-box">
                <!-- Affichage conditionnel basé sur le sélecteur d'onglet. Chaque ng-if correspond à un onglet différent. -->
                <div ng-if="tabselector == 'canton'">
                    <!-- Contenu pour le canton -->
                    <!-- Mise à jour des paramètres de requête basée sur le district sélectionné pour chaque contexte de données -->
                    {{
                    population.parameters['refine.district_id'] =
                    emplois.parameters['refine.district_id'] =
                    emploislatest.parameters['refine.district_id'] =
                    logementsyearly.parameters['refine.district_id'] =
                    logementslatest.parameters['refine.district_id'] =
                    vacants.parameters['refine.district_id'] =
                    education.parameters['refine.district_id_domicile'] =
                    educationlatest.parameters['refine.district_id_domicile'] =
                    educationecolelatest.parameters['refine.district_id_ecole'] =
                    (selected.districts | toObject:'code' | keys);
                    ""}}

                    <!-- Mise à jour des paramètres de requête basée sur la commune sélectionnée pour chaque contexte de données, lorsque dans l'onglet Districts -->
                    {{
                    population.parameters['refine.commune_id'] =
                    emplois.parameters['refine.commune_id'] =
                    emploislatest.parameters['refine.commune_id'] =
                    logementsyearly.parameters['refine.commune_id']=
                    logementslatest.parameters['refine.commune_id']=
                    vacants.parameters['refine.commune_id']=
                    education.parameters['refine.commune_id_domicile']=
                    educationlatest.parameters['refine.commune_id_domicile']=
                    educationecolelatest.parameters['refine.commune_id_ecole']=
                    (selected.communes | toObject:'code' | keys);
                    ""}}
                </div>
                <div ng-if="tabselector == 'districts'">
                    <!-- Filtre pour les districts: Permet de sélectionner un district pour affiner les données affichées -->
                    <section class=section-filter>
                        <div class="ods-select">
                            <!-- Sélection d'un district à partir d'une liste déroulante -->
                            <ods-select selected-values="selected.districts"
                                        placeholder="Choisir un district"
                                        label-modifier="district"
                                        value-modifier="{'code':district_id,'name':district}"
                                        options="values.districts"
                                        multiple="false">
                            </ods-select>
                            <!-- Mise à jour des paramètres de requête basée sur le district sélectionné pour chaque contexte de données -->
                            {{
                            population.parameters['refine.district_id'] =
                            emplois.parameters['refine.district_id'] =
                            emploislatest.parameters['refine.district_id'] =
                            logementsyearly.parameters['refine.district_id'] =
                            logementslatest.parameters['refine.district_id'] =
                            vacants.parameters['refine.district_id'] =
                            education.parameters['refine.district_id_domicile'] =
                            educationlatest.parameters['refine.district_id_domicile'] =
                            educationecolelatest.parameters['refine.district_id_ecole'] =
                            (selected.districts | toObject:'code' | keys);
                            ""}}

                            <!-- Mise à jour des paramètres de requête basée sur la commune sélectionnée pour chaque contexte de données, lorsque dans l'onglet Districts -->
                            {{
                            population.parameters['refine.commune_id'] =
                            emplois.parameters['refine.commune_id'] =
                            emploislatest.parameters['refine.commune_id'] =
                            logementsyearly.parameters['refine.commune_id']=
                            logementslatest.parameters['refine.commune_id']=
                            vacants.parameters['refine.commune_id']=
                            education.parameters['refine.commune_id_domicile']=
                            educationlatest.parameters['refine.commune_id_domicile']=
                            educationecolelatest.parameters['refine.commune_id_ecole']=
                            (selected.communes | toObject:'code' | keys);
                            ""}}
                        </div>
                    </section>
                </div>
                <div ng-if="tabselector == 'communes'">
                    <!-- Filtre pour les communes: Permet de sélectionner une commune pour affiner les données affichées -->
                    <section class=section-filter>
                        <div class="ods-select">
                            <!-- Sélection d'une commune à partir d'une liste déroulante -->
                            <ods-select selected-values="selected.communes"
                                        placeholder="Choisir une commune"
                                        label-modifier="commune"
                                        value-modifier="{'code':commune_id,'name':commune}"
                                        options="values.communes"
                                        multiple="false">
                            </ods-select>
                            <!-- Mise à jour des paramètres de requête basée sur le district sélectionné pour chaque contexte de données, lorsque dans l'onglet Communes -->
                            {{
                            population.parameters['refine.district_id'] =
                            emplois.parameters['refine.district_id'] =
                            emploislatest.parameters['refine.district_id'] =
                            logementsyearly.parameters['refine.district_id'] =
                            logementslatest.parameters['refine.district_id'] =
                            vacants.parameters['refine.district_id'] =
                            education.parameters['refine.district_id_domicile'] =
                            educationlatest.parameters['refine.district_id_domicile'] =
                            educationecolelatest.parameters['refine.district_id_ecole'] =
                            (selected.districts | toObject:'code' | keys);
                            ""}}

                            <!-- Mise à jour des paramètres de requête basée sur la commune sélectionnée pour chaque contexte de données -->
                            {{
                            population.parameters['refine.commune_id'] =
                            emplois.parameters['refine.commune_id'] =
                            emploislatest.parameters['refine.commune_id'] =
                            logementsyearly.parameters['refine.commune_id']=
                            logementslatest.parameters['refine.commune_id']=
                            vacants.parameters['refine.commune_id']=
                            education.parameters['refine.commune_id_domicile']=
                            educationlatest.parameters['refine.commune_id_domicile']=
                            educationecolelatest.parameters['refine.commune_id_ecole'] =
                            (selected.communes | toObject:'code' | keys);
                            ""}}

                        </div>
                    </section>
                </div>

                <!-- Section Population -->
                <section class=section>
                    <h2>
                        Population
                    </h2>
                    <div class="section-bloc">
                        <div class="kpi-container">
                            <!-- Carte KPI affichant la population totale résidente permanente -->
                            <div class="kpi-card">
                                <div class="kpi-content"
                                     ods-analysis="populationtotal"
                                     ods-analysis-context="population"
                                     ods-analysis-x="annee"
                                     ods-analysis-serie-total="SUM(nb)"
                                     ods-analysis-sort="-x">
                                    <i class="kpi-icon fa fa-users" aria-hidden="true"></i>
                                    <div class="kpi-value">
                                        {{ populationtotal.results[0].total | number}}
                                    </div>
                                    <div class="kpi-description">
                                        Population résidente permanente, en {{populationtotal.results[0].x.year}}
                                    </div>
                                    <div class="kpi-source-link">
                                        <a href="/explore/dataset/01_02_age_5_sex_natio/table" target="_blank">Voir la source</a>
                                    </div>
                                </div>
                            </div>
                            <!-- Carte KPI affichant le pourcentage de la population étrangère-->
                            <div class="kpi-card">
                                <div class="kpi-content"
                                     ods-analysis="populationtotal"
                                     ods-analysis-context="population"
                                     ods-analysis-x="annee"
                                     ods-analysis-serie-total="SUM(nb)"
                                     ods-analysis-sort="-x">
                                    <div class="kpi-content" 
                                         ods-adv-analysis="analysisetranger"
                                         ods-adv-analysis-context="population"
                                         ods-adv-analysis-select="sum(nb) as count"
                                         ods-adv-analysis-where="nationalite_categorie_fr = 'Etranger' and year(annee) = {{populationtotal.results[0].x.year}}">
                                        <i class="kpi-icon fa fa-globe" aria-hidden="true"></i>
                                        <div class="kpi-value">
                                            {{ analysisetranger[0].count / populationtotal.results[0].total * 100 | number : 1}} %
                                        </div>
                                        <div class="kpi-description">
                                            Taux de population étrangère, 
                                            <br>
                                            en {{populationtotal.results[0].x.year}}
                                        </div>
                                        <div class="kpi-source-link">
                                            <a href="/explore/dataset/01_02_age_5_sex_natio/table" target="_blank">Voir la source</a>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            <div class="kpi-content">
                                <a href="https://www.fr.ch/deef/sstat/statistiques-par-themes/effectif-et-evolution" class="btn" target="_blank">Pour en savoir plus</a>
                            </div>
                        </div>
                        <div class="graph-container">
                            <!-- Pyramides de la population par catégorie d'âge et genre -->
                            <div class="graph-card">
                                <div ng-init="variables = {'index' : {}, 'max' : {}, 'displayvalues' : false};
                                              agefield = 'classe_d_age_5ans_fr';
                                              genderfield = 'genre';
                                              valuefield = 'nb';
                                              yearfield = 'annee'">

                                    <!-- Analysis to get the maximum year -->
                                    <div ods-adv-analysis="maxyear"
                                         ods-adv-analysis-context="population"
                                         ods-adv-analysis-select="max(year({{yearfield}})) as maxyear">


                                        <div ods-adv-analysis="analysis"
                                             ods-adv-analysis-context="population"
                                             ods-adv-analysis-select="sum({{valuefield}}) as pyramidnumber"
                                             ods-adv-analysis-group-by="{{genderfield}}, {{agefield}}"
                                             ods-adv-analysis-order-by="{{agefield}} DESC"
                                             ods-adv-analysis-where="year({{yearfield}}) = {{maxyear[0].maxyear}}">
                                            <h3>
                                                Pyramide des âges par genre, en {{maxyear[0].maxyear}}
                                            </h3>
                                            <div ods-adv-analysis="totalbygender"
                                                 ods-adv-analysis-context="population"
                                                 ods-adv-analysis-group-by="{{genderfield}}"
                                                 ods-adv-analysis-select="SUM({{valuefield}}) as totalgender"
                                                 ods-adv-analysis-order-by="{{genderfield}}"
                                                 ods-adv-analysis-where="year(annee) = {{maxyear[0].maxyear}}">
                                                <div ods-subaggregation="analysis"
                                                     ods-subaggregation-serie-maxcount="MAX(pyramidnumber)">
                                                    {{ variables.max['pyramidnumber'] = results[0].maxcount ; "" }}
                                                    <div ng-repeat="result in analysis">
                                                        <div
                                                             ng-init="variables.index[result[agefield]] = variables.index[result[agefield]] || {};
                                                                      variables.index[result[agefield]][result[genderfield]] = result.pyramidnumber">
                                                        </div>
                                                    </div>
                                                </div>
                                                <!--- the pyramid --->
                                                <div class="pyramid-line">
                                                    <!--- left side : title and total --->
                                                    <div class="pyramid-side pyramid-side-left">
                                                        {{totalbygender[0][genderfield]}} (total : {{ totalbygender[0].totalgender | number }})
                                                    </div>
                                                    <!-- middle : title --->
                                                    <div class="pyramid-middle">Age</div>
                                                    <!--- right side : title and total --->
                                                    <div class="pyramid-side pyramid-side-right">
                                                        {{totalbygender[1][genderfield]}} (total : {{ totalbygender[1].totalgender | number }})
                                                    </div>
                                                </div>
                                                <div class="pyramid-line" ng-repeat="i in variables.index|keys">
                                                    <!--- left side : bars --->
                                                    <div class="pyramid-side pyramid-side-left">
                                                        <div class="fond_bar" style="width: 100%">
                                                            <div
                                                                 class="bar"
                                                                 style="width : {{ variables.index[i][totalbygender[0][genderfield]]*100/variables.max['pyramidnumber'] || 0 }}%"
                                                                 ></div>
                                                        </div>
                                                        <!--- left values to be displayed when the switch button is on --->
                                                        <div class="pyramid-value left">
                                                            <span ng-if="variables.displayvalues == true">{{variables.index[i][totalbygender[0][genderfield]] | number}}</span>
                                                        </div>
                                                    </div>
                                                    <!--- middle : the different age classes titles --->
                                                    <div class="pyramid-middle">{{ i }}</div>
                                                    <!--- right side : bars --->
                                                    <div class="pyramid-side pyramid-side-right">
                                                        <div class="fond_bar" style="width: 100%">
                                                            <div
                                                                 class="bar"
                                                                 style="width : {{ variables.index[i][totalbygender[1][genderfield]]*100/variables.max['pyramidnumber'] || 0 }}%"
                                                                 ></div>
                                                        </div>
                                                        <!--- right values to be displayed when the switch button is on --->
                                                        <div class="pyramid-value right">
                                                            <span ng-if="variables.displayvalues == true">
                                                                {{variables.index[i][totalbygender[1][genderfield]] | number}}</span>
                                                        </div>
                                                    </div>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                    <!--- switch button to display values --->
                                    <div class="row">
                                        <div class="col-sm-6">
                                            <div class="pyramid-switch">
                                                <p>Montrer les valeurs:</p>
                                                <label class="switch">
                                                    <input
                                                           class="switch-input"
                                                           type="checkbox"
                                                           ng-model="variables.displayvalues"
                                                           ng-true-value="true"
                                                           ng-false-value="false"
                                                           ng-checked="variables.view == true"/>
                                                    <div class="switch-button">
                                                        <span class="switch-button-left">OFF</span>
                                                        <span class="switch-button-right">ON</span>
                                                    </div>
                                                </label>
                                            </div>
                                        </div>
                                        <div class="col-sm-6"></div>
                                    </div>
                                </div>
                                <div class="kpi-content">
                                    <div class="kpi-source-link">
                                        <a href="/explore/dataset/01_02_age_5_sex_natio/table" target="_blank">Voir la source</a>
                                    </div>
                                </div>
                            </div>
                            <!-- Visualisation de l'évolution de la population résidente permanente sur les années -->
                            <div class="graph-card">
                                <div ods-adv-analysis="calculateyear"
                                     ods-adv-analysis-context="population"
                                     ods-adv-analysis-select="max(year(annee)) as lastyear">
                                    <h3>
                                        Population résidente permanente, de 2010 à {{calculateyear[0].lastyear}}
                                    </h3>
                                </div>
                                <ods-chart display-legend="false" label-x=""
                                           single-y-axis="true"
                                           single-y-axis-label = "Personnes"
                                           class="no-bg"
                                           scientific-display=False
                                           min=0>
                                    <ods-chart-query context='population' field-x='annee'>
                                        <ods-chart-serie chart-type='line' function-y="SUM" expression-y='nb' color='#96aac3'></ods-chart-serie>
                                    </ods-chart-query>
                                </ods-chart>
                                <div class="kpi-content">
                                    <div class="kpi-source-link">
                                        <a href="/explore/dataset/01_02_age_5_sex_natio/table" target="_blank">Voir la source</a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>

                <section class="section">
                    <hr>
                </section>   
                <!-- Section Emplois -->
                <section class="section">
                    <div ods-adv-analysis="calculateyear"
                         ods-adv-analysis-context="emplois"
                         ods-adv-analysis-select="max(year(annee)) as lastyear">
                        <!--******      Filter on current year         ****-->
                        {{ emploislatest.parameters['refine.annee'] = calculateyear[0].lastyear  ; "" }} 
                        <h2>Emplois</h2>
                        <div class="section-bloc">
                            <div class="kpi-container">
                                <div ods-adv-analysis="emploishommes"
                                     ods-adv-analysis-context="emplois"
                                     ods-adv-analysis-select="SUM(emplois_hommes) as sum"
                                     ods-adv-analysis-where="year(annee) = {{calculateyear[0].lastyear}}">
                                    <div ods-adv-analysis="emploisfemmes"
                                         ods-adv-analysis-context="emplois"
                                         ods-adv-analysis-select="SUM(emplois_femmes) as sum"
                                         ods-adv-analysis-where="year(annee) = {{calculateyear[0].lastyear}}"> 
                                        <div class="kpi-card">
                                            <div class="kpi-content">
                                                <i class="kpi-icon fa fa-briefcase" aria-hidden="true"></i>
                                                <div class="kpi-value">
                                                    {{emploishommes[0].sum + emploisfemmes[0].sum | number }}
                                                </div>
                                                <div class="kpi-description">
                                                    Emplois, en {{calculateyear[0].lastyear}}
                                                </div>
                                                <div class="kpi-source-link">
                                                    <a href="/explore/dataset/06_02_etablissements_emplois_branches/table" target="_blank">Voir la source</a>
                                                </div>
                                            </div>
                                        </div>
                                        <div class="kpi-card">
                                            <div class="kpi-content">
                                                <i class="kpi-icon icofont-businesswoman" aria-hidden="true"></i>
                                                <div class="kpi-value">
                                                    {{ emploisfemmes[0].sum / (emploishommes[0].sum + emploisfemmes[0].sum) * 100 | number:1 }} %
                                                </div>
                                                <div class="kpi-description">
                                                    Part des emplois occupés par des femmes, en {{calculateyear[0].lastyear}}
                                                </div>
                                                <div class="kpi-source-link">
                                                    <a href="/explore/dataset/06_02_etablissements_emplois_branches/table" target="_blank">Voir la source</a>
                                                </div>
                                            </div>
                                        </div>
                                        <div class="kpi-content">
                                            <a href="https://www.fr.ch/deef/sstat/statistiques-par-themes/entreprises-et-emplois" class="btn" target="_blank">Pour en savoir plus</a>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            <div class="graph-container">
                                <!-- Visualisation des emplois par secteur -->
                                <div class="graph-card">
                                    <h3>Emplois par secteur, en {{calculateyear[0].lastyear}}</h3>
                                    <ods-chart class="no-bg" labels-x-length="20">
                                        <ods-chart-query context='emploislatest' field-x='noga08_secteur_txt_fr'>
                                            <ods-chart-serie chart-type='pie' function-y="SUM" expression-y='emplois_hommes + emplois_femmes' labelsposition="outside"></ods-chart-serie>
                                        </ods-chart-query>
                                    </ods-chart>
                                    <div class="kpi-content">
                                        <div class="kpi-source-link">
                                            <a href="/explore/dataset/06_02_etablissements_emplois_branches/table" target="_blank">Voir la source</a>
                                        </div>
                                    </div>
                                </div>
                                <!-- Visualisation de l'évolution du nombre d'emplois au fil des ans -->
                                <div class="graph-card">
                                    <h3>Emplois, de 2011 à {{calculateyear[0].lastyear}}</h3>
                                    <ods-chart display-legend="false" label-x=""
                                               single-y-axis="true"
                                               single-y-axis-label = "Emplois"
                                               class="no-bg"
                                               scientific-display=False
                                               min=0>
                                        <ods-chart-query context='emplois' field-x='annee'>
                                            <ods-chart-serie chart-type='line' function-y="SUM" expression-y='emplois_femmes + emplois_hommes' color='#96aac3'></ods-chart-serie>
                                        </ods-chart-query>
                                    </ods-chart>
                                    <div class="kpi-content">
                                        <div class="kpi-source-link">
                                            <a href="/explore/dataset/06_02_etablissements_emplois_branches/table" target="_blank">Voir la source</a>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>
                <section class="section">
                    <hr>
                </section>  

                <!-- Section  Logements-->
                <section class="section">
                    <div ods-adv-analysis="calculateyear"
                         ods-adv-analysis-context="logementslatest"
                         ods-adv-analysis-select="max(year(annee)) as lastyear">
                        <!--******      Filter on current year         ****-->
                        {{ logementslatest.parameters['refine.annee'] = calculateyear[0].lastyear  ; "" }} 
                        <div ods-adv-analysis="lastyearvacants"
                             ods-adv-analysis-context="vacants"
                             ods-adv-analysis-select="max(year(statyear_taux_log_vacant)) as max">
                            <h2>Logements</h2>
                            <div class="section-bloc">
                                <div class="kpi-container">
                                    <div ods-adv-analysis="logementstotal"
                                         ods-adv-analysis-context="logementslatest"
                                         ods-adv-analysis-select="SUM(nb) as sum">
                                        <div ods-adv-analysis="analysislogements"
                                             ods-adv-analysis-context="logementslatest"
                                             ods-adv-analysis-select="sum(nb) as count"
                                             ods-adv-analysis-where="categorie_batiment = 'Maison individuelle'">

                                            <div class="kpi-card">
                                                <div class="kpi-content">
                                                    <i class="kpi-icon bi bi-house-door-fill" aria-hidden="true"></i>
                                                    <div class="kpi-value">
                                                        {{ analysislogements[0].count / logementstotal[0].sum * 100 | number : 1}} %
                                                    </div>
                                                    <div class="kpi-description">
                                                        Taux de logements en maison individuelle, en {{calculateyear[0].lastyear}}
                                                    </div>
                                                    <div class="kpi-source-link">
                                                        <a href="/explore/dataset/09_03_parc_log_selon_categorie_batiment_et_nbre_pieces_des_2010/table" target="_blank">Voir la source</a>
                                                    </div>
                                                </div>   
                                            </div>
                                        </div>
                                    </div>
                                        <div ods-adv-analysis="parc"
                                             ods-adv-analysis-context="vacants"
                                             ods-adv-analysis-select="SUM(totalparc) as sum"
                                             ods-adv-analysis-where="year(statyear_taux_log_vacant) = {{lastyearvacants[0].max}}">
                                            <div ods-adv-analysis="vacantstotal"
                                                 ods-adv-analysis-context="vacants"
                                                 ods-adv-analysis-select="sum(totlw) as sum"
                                                 ods-adv-analysis-where="year(statyear_taux_log_vacant) = {{lastyearvacants[0].max}}">
                                                <div class="kpi-card" ng-if="tabselector != 'canton' && tabselector != 'districts'">
                                                    <div class="kpi-content">
                                                        <i class="kpi-icon bi-house-door" aria-hidden="true"></i>
                                                        <div class="kpi-value">
                                                            {{ vacantstotal[0].sum / parc[0].sum * 100 | number: 2 }} %
                                                        </div>
                                                        <div class="kpi-description">
                                                            Taux de logements vacants, en {{lastyearvacants[0].max}}
                                                        </div>
                                                        <div class="kpi-source-link">
                                                            <a href="/explore/dataset/09_03_log_vacants_taux_des_1975/table/" target="_blank">Voir la source</a>
                                                        </div>
                                                    </div>
                                                </div> 
                                                <div class="kpi-content">
                                                    <a href="https://www.fr.ch/deef/sstat/statistiques-par-themes/logements" class="btn" target="_blank">Pour en savoir plus</a>
                                                </div>
                                            </div>
                                        </div>
                                </div>
                                <div class="graph-container">
                                    <!-- Visualisation de la distribution de logements par nombre de pièces -->
                                    <div class="graph-card">
                                        <h3>Logements par nombre de pièces, en {{calculateyear[0].lastyear}}</h3>
                                        <ods-chart display-legend="false" single-y-axis="true" label-x="Nombre de pièces"
                                                   single-y-axis-label = 'Logements'
                                                   class="no-bg darkgrey-chart-series"
                                                   scientific-display=False>
                                            <ods-chart-query context='logementslatest' field-x='nombre_de_pieces'>
                                                <ods-chart-serie chart-type='column' function-y="SUM" expression-y='nb' color='#96aac3'></ods-chart-serie>
                                            </ods-chart-query>
                                        </ods-chart>
                                        <div class="kpi-content">
                                            <div class="kpi-source-link">
                                                <a href="/explore/dataset/09_03_parc_log_selon_categorie_batiment_et_nbre_pieces_des_2010/table" target="_blank">Voir la source</a>
                                            </div>
                                        </div>
                                    </div>
                                    <!-- Visualisation de l'évolution du parc de logements au fil des ans -->
                                    <div class="graph-card">
                                        <h3>Parc de logements, de 2010 à {{calculateyear[0].lastyear}}</h3>
                                        <ods-chart display-legend="false" label-x=""
                                                   single-y-axis="true"
                                                   single-y-axis-label = "Logements"
                                                   class="no-bg"
                                                   scientific-display=False
                                                   min=0>
                                            <ods-chart-query context='logementsyearly' field-x='annee' timescale="year">
                                                <ods-chart-serie expression-y="nb" chart-type="line" function-y="SUM" color='#96aac3'></ods-chart-serie>
                                            </ods-chart-query>
                                        </ods-chart>
                                        <div class="kpi-content">
                                            <div class="kpi-source-link">
                                                <a href="/explore/dataset/09_03_parc_log_selon_categorie_batiment_et_nbre_pieces_des_2010/table" target="_blank">Voir la source</a>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>
                <section class="section">
                    <hr>
                </section>   
                <!-- Section Education -->
                <section class="section">
                    <div ods-adv-analysis="yeareducation"
                         ods-adv-analysis-context="education"
                         ods-adv-analysis-select="max(year(annee)) as max">  
                        <!--******      Filter on current year         ****-->
                        {{ educationlatest.parameters['refine.annee'] = yeareducation[0].max  ; "" }}  
                        {{ educationecolelatest.parameters['refine.annee'] = yeareducation[0].max  ; "" }}  
                        <h2>
                            Education
                        </h2>
                        <div class="section-bloc">
                            <div class="kpi-container">
                                <div class="kpi-card">
                                    <div class="kpi-content"
                                         ods-aggregation="elevestotal"
                                         ods-aggregation-context="educationlatest"
                                         ods-aggregation-function="SUM"
                                         ods-aggregation-expression="eleves">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="56" height="56" fill="#5477a1" class="bi bi-mortarboard-fill" viewBox="0 0 16 16">
                                            <path d="M8.211 2.047a.5.5 0 0 0-.422 0l-7.5 3.5a.5.5 0 0 0 .025.917l7.5 3a.5.5 0 0 0 .372 0L14 7.14V13a1 1 0 0 0-1 1v2h3v-2a1 1 0 0 0-1-1V6.739l.686-.275a.5.5 0 0 0 .025-.917z"/>
                                            <path d="M4.176 9.032a.5.5 0 0 0-.656.327l-.5 1.7a.5.5 0 0 0 .294.605l4.5 1.8a.5.5 0 0 0 .372 0l4.5-1.8a.5.5 0 0 0 .294-.605l-.5-1.7a.5.5 0 0 0-.656-.327L8 10.466z"/>
                                        </svg>
                                        <div class="kpi-value">
                                            {{ elevestotal | number }}
                                        </div>
                                        <div class="kpi-description">
                                            Elèves (dénombrés au domicile), en {{yeareducation[0].max}}
                                        </div>
                                        <div class="kpi-source-link">
                                            <a href="/explore/dataset/15_02_eleves_lieu_domicile/table" target="_blank">Voir la source</a>
                                        </div>
                                    </div>
                                </div>
                                <div class="kpi-card">
                                    <div class="kpi-content"
                                         ods-aggregation="elevesecoletotal"
                                         ods-aggregation-context="educationecolelatest"
                                         ods-aggregation-function="SUM"
                                         ods-aggregation-expression="eleves">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="56" height="56" fill="#5477a1" class="bi bi-mortarboard" viewBox="0 0 16 16">
                                            <path d="M8.211 2.047a.5.5 0 0 0-.422 0l-7.5 3.5a.5.5 0 0 0 .025.917l7.5 3a.5.5 0 0 0 .372 0L14 7.14V13a1 1 0 0 0-1 1v2h3v-2a1 1 0 0 0-1-1V6.739l.686-.275a.5.5 0 0 0 .025-.917zM8 8.46 1.758 5.965 8 3.052l6.242 2.913z"/>
                                            <path d="M4.176 9.032a.5.5 0 0 0-.656.327l-.5 1.7a.5.5 0 0 0 .294.605l4.5 1.8a.5.5 0 0 0 .372 0l4.5-1.8a.5.5 0 0 0 .294-.605l-.5-1.7a.5.5 0 0 0-.656-.327L8 10.466zm-.068 1.873.22-.748 3.496 1.311a.5.5 0 0 0 .352 0l3.496-1.311.22.748L8 12.46z"/>
                                        </svg>
                                        <div class="kpi-value">
                                            {{ elevesecoletotal | number }}
                                        </div>
                                        <div class="kpi-description">
                                            Elèves (dénombrés au lieu d’école), en {{yeareducation[0].max}}
                                        </div>
                                        <div class="kpi-source-link">
                                            <a href="/explore/dataset/15_02_eleves_lieu_ecole/table" target="_blank">Voir la source</a>
                                        </div>
                                    </div>
                                </div>
                                <div class="kpi-content">
                                    <a href="https://www.fr.ch/deef/sstat/statistiques-par-themes/personnes-en-formation" class="btn" target="_blank">Pour en savoir plus</a>
                                </div>
                            </div>
                            <div class="graph-container">
                                <!-- Visualisation de la distribution de logements par nombre de pièces -->
                                <div class="graph-card">
                                    <h3>
                                        Elèves, par degré d'enseignement, en {{yeareducation[0].max}}
                                    </h3>
                                    <h5>
                                        Dénombrés au domicile
                                    </h5>
                                    <ods-chart display-legend="false" single-y-axis="true" label-x="" labels-x-length="50"
                                               single-y-axis-label = 'Elèves'
                                               class="no-bg darkgrey-chart-series"
                                               scientific-display="false">
                                        <ods-chart-query context='educationlatest' field-x='classification_ch2'>
                                            <ods-chart-serie chart-type='bar' function-y="SUM" expression-y='eleves' color='#96aac3'></ods-chart-serie>
                                        </ods-chart-query>
                                    </ods-chart>
                                    <div class="kpi-content">
                                        <div class="kpi-source-link">
                                            <a href="/explore/dataset/15_02_eleves_lieu_domicile/table" target="_blank">Voir la source</a>
                                        </div>
                                    </div>
                                </div>
                                <!-- Visualisation de l'évolution du nombre d'élèves au fil des ans -->
                                <div class="graph-card">
                                    <h3>
                                        Elèves, de 2010 à {{yeareducation[0].max}}
                                    </h3>
                                    <h5>
                                        Dénombrés au domicile
                                    </h5>
                                    <ods-chart display-legend="false" label-x=""
                                               single-y-axis="true"
                                               single-y-axis-label = "Elèves"
                                               class="no-bg"
                                               scientific-display=False
                                               min=0>
                                        <ods-chart-query context='education' field-x='annee'>
                                            <ods-chart-serie chart-type='line' function-y="SUM" expression-y='eleves' color='#96aac3'></ods-chart-serie>
                                        </ods-chart-query>
                                    </ods-chart>
                                    <div class="kpi-content">
                                        <div class="kpi-source-link">
                                            <a href="/explore/dataset/15_02_eleves_lieu_domicile/table" target="_blank">Voir la source</a>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>
            </div>
        </div>
    </ods-dataset-context>
</div>
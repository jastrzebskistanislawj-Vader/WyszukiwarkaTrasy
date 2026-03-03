<template>
<div>
    <b-sidebar id="sidebar-variant2" ref="sidebar2" title="Wyszukaj ścieżkę" bg-variant="dark" text-variant="light" shadow>
      <div class="px-3 py-3 AddInputs">

        <b-form-group label="Miejsce poczatkowe" label-class="pb-1" class="mb-4">
           
                <b-form-input type="text" min="0" step="1" id="Place" v-model="SearchStartPlace" size="sm" placeholder="Wyszukuj nazwę początkową"></b-form-input>
                <b-form-select @change="ValidationPlace('StartPlaceList')" aria-describedby="input-live-feedback" :state="ValidationBool.StartPlace"  class="w-100" v-model="NewPlace.StartPlace" :options="Find(SearchStartPlace)"  :select-size="4"></b-form-select>

        </b-form-group>

        <hr class="HrStyle"/>

        <b-form-group label="Miejsce końcowe" label-class="pb-1" class="mb-3">
           
                <b-form-input type="text" min="0" step="1" id="Place" v-model="SearchEndPlace" size="sm" placeholder="Wyszukuj nazwę końcową"></b-form-input>
                <b-form-select class="w-100" @change="ValidationPlace('EndPlaceList')" aria-describedby="input-live-feedback2" :state="ValidationBool.EndPlace" v-model="NewPlace.EndPlace" :options="Find(SearchEndPlace)"  :select-size="4"></b-form-select>

        </b-form-group>

        <b-button @click="FindNewPath" variant="outline-primary w-100">Znajdź ścieżkę</b-button>

        <div v-if="PathInfo.Cost !== null">
            <hr class="HrStyle">
            <label >Odległość całkowita: {{PathInfo.Cost}}</label>
            <label >Odległość jednostkowa 
                <ul>
                    <div v-for="(item,i) in PathInfo.NodeCost" :key="item">
                        <li>{{PathInfo.NodesName[i]}} - {{item}}</li>
                    </div>
                </ul>
            </label>
        </div>

      </div>
    </b-sidebar>
  </div>
</template>

<script>
export default {
    data(){
        return{
            ValidationBool:{
                StartPlace:null,
                Distance:null,
                EndPlace:null
            },

            NewPlace:{
                StartPlace:'',
                Distance:'',
                EndPlace:''
            },

            SelectList:[],
            SearchStartPlace:"",
            SearchEndPlace:null,

            AllNodes:[],

            PathInfo:{
                Cost:null,
                NodeCost:[],
                NodesName:[],
            }
        }
    },mounted(){
        this.RefreshList()
        this.$root.$refs.PathFinder = this;
    },
    methods:{
        Find(Searcher) {
            if(Searcher != null) return this.SelectList.filter(x=>x.toLowerCase().includes(Searcher.toLowerCase()))
            else return this.SelectList
        },
        async ValidationPlace(field){ 
            if(field=="StartPlaceList") this.ValidationBool.StartPlace = !await this.SelectQuery("EXISTS","match (p:Place{name:'"+this.NewPlace.StartPlace+"'}) WITH COUNT(p) > 0  as node_exists RETURN node_exists")
            if(field=="EndPlaceList") this.ValidationBool.EndPlace = !await this.SelectQuery("EXISTS","match (p:Place{name:'"+this.NewPlace.EndPlace+"'}) WITH COUNT(p) > 0  as node_exists RETURN node_exists")
        },
        ToSelectList(list){

            list.records.forEach(x => {
                let tempNode = this.AllNodes.find(y => y.Name === x._fields[0].properties.name)
                if(tempNode === undefined){
                    if(x._fields.length > 1){
                        this.AllNodes.push({
                            Name:x._fields[0].properties.name,
                            x:x._fields[0].properties.x,
                            y:x._fields[0].properties.y,
                            Relation:[{
                                Distance:x._fields[1].properties.km.low,
                                Place:x._fields[2].properties.name,
                            }]
                        })
                    } else {
                        this.AllNodes.push({
                            Name:x._fields[0].properties.name,
                            x:x._fields[0].properties.x,
                            y:x._fields[0].properties.y,
                            Relation:[]
                        })
                    }
                } else {
                    this.AllNodes.find(y => y.Name == x._fields[0].properties.name).Relation.push({
                            Distance:x._fields[1].properties.km.low,
                            Place:x._fields[2].properties.name,
                        })
                }
            })

            list.records.forEach(x => {
                if(!this.SelectList.includes(x._fields[0].properties.name)) this.SelectList.push(x._fields[0].properties.name)
            });

            console.log("To SelectList // AllNodes: ",this.AllNodes)
        },
        ToPathList(res){
            this.PathInfo.Cost = res.records[0]._fields[3]
            this.PathInfo.NodeCost = res.records[0]._fields[5]
            this.PathInfo.NodesName = res.records[0]._fields[4]
            this.$root.$refs.GraphBoard.SetPathList(res.records[0]._fields[4])
            console.log("Node path List: ",this.PathList)
        },
        async FindNewPath(){
            let checker = !await this.SelectQuery("EXISTS","CALL gds.graph.exists('myGraph') YIELD exists")
            console.log("IF TRUE THEST",checker)
            if(checker){
                await this.SelectQuery("PROJEC_GRAP_RMOVE","CALL gds.graph.drop('myGraph') YIELD graphName")
            }else{
                await this.CreateGraphProject();
            }
            
        },
        async CreateGraphProject(){
            this.SelectQuery("PROJEC_GRAP_CREATE","CALL gds.graph.project('myGraph','Place','DISTANCE',{relationshipProperties: 'km'})")
        },
        FindShortestPath(){ 
            this.SelectQuery("FIND_PATH","MATCH (source:Place {name: '"+this.NewPlace.StartPlace+"'}), (target:Place {name: '"+this.NewPlace.EndPlace+"'}) "+
                        "CALL gds.shortestPath.yens.stream('myGraph', { "+
                            "sourceNode: source, targetNode: target, k: 1, relationshipWeightProperty: 'km'}) "+
                        "YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs, path "+
                        "RETURN "+
                            "index, "+
                            "gds.util.asNode(sourceNode).name AS sourceNodeName, "+
                            "gds.util.asNode(targetNode).name AS targetNodeName, "+
                            "totalCost, "+
                            "[nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS nodeNames, "+
                            "costs, "+
                            "nodes(path) as path "+
                        "ORDER BY index")
        },
        RefreshList(){
            this.SelectQuery("SELECT","MATCH (Place1:Place)<-[Distance:DISTANCE]-(Place2:Place) RETURN Place1,Distance,Place2")
            this.SelectQuery("SELECT_SINGLE","MATCH (p:Place) WHERE NOT (p)-[:DISTANCE]-(:Place) RETURN p")
        },
        SelectQuery(type,query) {
            const session = this.$neo4j.getSession()
            return new Promise(resolve => {
                session.run(query)
                .then(res => {
                    console.log("Query:"+type+"  ",res)

                    if(type == "ADD"){
                        
                        this.NewPlace = { 
                            StartPlace:'',
                            Distance:'',
                            EndPlace:''
                        }
                        this.toast('b-toaster-bottom-right', true,'Zmiana została zapisana','Uwaga to mogło wybuchnąć :))')
                        this.RefreshList()
                    } 
                    else if(type == "SELECT"){
                        this.SelectList = [];
                        this.AllNodes = [];
                        this.ToSelectList(res);
                    }else if(type == "SELECT_SINGLE"){
                        this.ToSelectList(res);
                    }else if(type == "EXISTS"){
                        resolve(!res.records[0]._fields[0]);
                    }else if(type == "CHECK_RELATION"){
                        resolve(res.records.length>0 ? true : false);
                    }else if(type == "FIND_PATH"){
                        if(res.records.length == 0) this.toast('danger','b-toaster-bottom-right','Nie Ma takiej ścieżki','Uwaga to mogło wybuchnąć :))')
                        else this.ToPathList(res);
                    }else if(type == "PROJEC_GRAP_RMOVE"){
                        this.CreateGraphProject();
                        console.log("asdasd")
                    }else if(type == "PROJEC_GRAP_CREATE"){
                        this.FindShortestPath()
                         console.log("asdasd2")
                    }
                })
                .then(() => {
                    session.close()
                })
            });
        },
        toast(variant = null,toaster,mes,title) {
            this.counter++
            this.$bvToast.toast(mes, {
            title: title,
            toaster: toaster,
            solid: true,
            appendToast: true,
            variant: variant
            })
        },
    }
}
</script>

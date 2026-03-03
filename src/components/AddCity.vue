<template>
  <div>
    <b-sidebar id="sidebar-variant" ref="sidebar1" title="Dodaj miejsce" bg-variant="dark" text-variant="light" shadow>
      <div class="px-3 py-3 AddInputs">

        <b-form-group label="Miejsce poczatkowe" label-class="pb-1" class="mb-4">
            <b-form-checkbox v-model="ChackNewStartPlace" name="check-button" switch> 
                <div v-if="ChackNewStartPlace">Istaniejące</div><div v-else>Nowe</div> 
            </b-form-checkbox>
            <div v-if="ChackNewStartPlace">
                <b-form-input type="text" min="0" step="1" id="Place" v-model="SearchStartPlace" size="sm" placeholder="Wyszukuj nazwę początkową"></b-form-input>
                <b-form-select @change="ValidationPlace('StartPlaceList')" aria-describedby="input-live-feedback" :state="ValidationBool.StartPlace" v-if="ChackNewStartPlace" class="w-100" v-model="NewPlace.StartPlace" :options="Find(SearchStartPlace)"  :select-size="4"></b-form-select>
                <b-form-invalid-feedback id="input-live-feedback">
                    Istnieje już taka miejscowość
                </b-form-invalid-feedback>
            </div>
            <div v-else>
                <b-form-input @change="ValidationPlace('StartPlace')" aria-describedby="input-live-feedback" :state="ValidationBool.StartPlace" type="text" id="Place" v-model="NewPlace.StartPlace" size="sm" placeholder="Podaj nazwę początkową"></b-form-input>
                <b-form-invalid-feedback id="input-live-feedback">
                    Istnieje już taka miejscowość
                </b-form-invalid-feedback>
            </div>
            
        </b-form-group>

        <hr class="HrStyle">

        <b-form-group label="Odległość" label-class="pb-1" class="mb-4">
            <b-form-input @change="ValidationPlace('Distance')" aria-describedby="input-live-feedbackDist" :state="ValidationBool.Distance" type="number" min="1" step="1" id="Place" v-model="NewPlace.Distance" size="sm" placeholder="Podaj dystans"></b-form-input>
            <b-form-invalid-feedback id="input-live-feedbackDist">
                Odległość nie może być mniejsza od 1
            </b-form-invalid-feedback>
        </b-form-group>
     
        <hr class="HrStyle">

        <b-form-group label="Miejsce końcowe" label-class="pb-1" class="mb-3">
            <b-form-checkbox v-model="ChackNewEndPlace" name="check-button" switch> 
                <div v-if="ChackNewEndPlace">Istaniejące</div><div v-else>Nowe</div> 
            </b-form-checkbox>
            <div v-if="ChackNewEndPlace">
                <b-form-input type="text" min="0" step="1" id="Place" v-model="SearchEndPlace" size="sm" placeholder="Wyszukuj nazwę końcową"></b-form-input>
                <b-form-select v-if="ChackNewEndPlace" class="w-100" @change="ValidationPlace('EndPlaceList')" aria-describedby="input-live-feedback2" :state="ValidationBool.EndPlace" v-model="NewPlace.EndPlace" :options="Find(SearchEndPlace)"  :select-size="4"></b-form-select>
                <b-form-invalid-feedback id="input-live-feedback2">
                Istnieje już taka miejscowość
            </b-form-invalid-feedback>
            </div>
            <div v-else>
                <b-form-input @change="ValidationPlace('EndPlace')" aria-describedby="input-live-feedback2" :state="ValidationBool.EndPlace" type="text" id="Place" v-model="NewPlace.EndPlace" size="sm" placeholder="Podaj nazwę końcową"></b-form-input>
                <b-form-invalid-feedback id="input-live-feedback2">
                Istnieje już taka miejscowość
            </b-form-invalid-feedback>
            </div>
            
        </b-form-group>

        <b-button @click="AddPlace" variant="outline-primary w-100">Dodaj</b-button>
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
            selectTarget:null,
            
            ChackNewEndPlace:false,
            ChackNewStartPlace:false,

            NewPlace:{
                StartPlace:'',
                Distance:'',
                EndPlace:''
            },

            SelectList:[],
            SearchStartPlace:"",
            SearchEndPlace:null,

            AllNodes:[],
            
        }
    },
    watch:{
        AllNodes(){
            this.$emit('AllNodesList',this.AllNodes);
        }
    },
    mounted(){
            this.RefreshList();
            this.$root.$refs.AddCity = this;
    },
    methods:{
        Find(Searcher) {
            if(Searcher != null) return this.SelectList.filter(x=>x.toLowerCase().includes(Searcher.toLowerCase()))
            else return this.SelectList
        },
        async ValidationPlace(field){ 

            if(field=="StartPlace") this.ValidationBool.StartPlace = await this.SelectQuery("EXISTS","match (p:Place{name:'"+this.NewPlace.StartPlace+"'}) WITH COUNT(p) > 0  as node_exists RETURN node_exists")
            if(field=="EndPlace") this.ValidationBool.EndPlace = await this.SelectQuery("EXISTS","match (p:Place{name:'"+this.NewPlace.EndPlace+"'}) WITH COUNT(p) > 0  as node_exists RETURN node_exists")
            
            if(field=="StartPlaceList") this.ValidationBool.StartPlace = !await this.SelectQuery("EXISTS","match (p:Place{name:'"+this.NewPlace.StartPlace+"'}) WITH COUNT(p) > 0  as node_exists RETURN node_exists")
            if(field=="EndPlaceList") this.ValidationBool.EndPlace = !await this.SelectQuery("EXISTS","match (p:Place{name:'"+this.NewPlace.EndPlace+"'}) WITH COUNT(p) > 0  as node_exists RETURN node_exists")
            
            if(field=="Distance") this.NewPlace.Distance > 0 ? this.ValidationBool.Distance = true : this.ValidationBool.Distance = false;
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
        async AddPlace(){
            if(this.ValidationBool.StartPlace && this.NewPlace.EndPlace === "" && this.NewPlace.Distance === "" && this.NewPlace.StartPlace !== ""){
                this.SelectQuery("ADD","create (n:Place{name:'"+this.NewPlace.StartPlace+"',x:0.1,y:0.1}) return n")
            }
            else if(!this.ValidationBool.StartPlace || !this.ValidationBool.EndPlace || !this.ValidationBool.Distance) alert("Popraw błędy w formularzu !!")
            else {
                if(this.NewPlace.EndPlace !== "" && this.NewPlace.Distance !== "" && this.NewPlace.StartPlace !== "" && this.NewPlace.StartPlace != this.NewPlace.EndPlace){
                    if(!this.ChackNewEndPlace && !this.ChackNewStartPlace){
                        this.SelectQuery("ADD","CREATE (pe:Place{name:'"+this.NewPlace.EndPlace+"',x:0.1,y:0.1})"+
                        "CREATE (ps:Place{name:'"+this.NewPlace.StartPlace+"',x:0.1,y:0.1})"+
                        "CREATE (ps)<-[:DISTANCE {km:"+this.NewPlace.Distance+"}]-(pe) "+
                        "CREATE (ps)-[:DISTANCE {km:"+this.NewPlace.Distance+"}]->(pe) "+
                        "RETURN ps,pe")
                    }
                    else if(!this.ChackNewStartPlace && this.ChackNewEndPlace){
                        this.SelectQuery("ADD","MATCH p = (pe:Place) WHERE pe.name = '"+this.NewPlace.EndPlace+"' "+
                        "CREATE (ps:Place{name:'"+this.NewPlace.StartPlace+"',x:0.1,y:0.1})"+
                        "CREATE (ps)<-[:DISTANCE {km:"+this.NewPlace.Distance+"}]-(pe) "+
                        "CREATE (ps)-[:DISTANCE {km:"+this.NewPlace.Distance+"}]->(pe) "+
                        "RETURN ps,pe")
                    }else if(this.ChackNewStartPlace && !this.ChackNewEndPlace){
                        this.SelectQuery("ADD","MATCH p = (ps:Place) WHERE ps.name = '"+this.NewPlace.StartPlace+"' "+
                        "CREATE (pe:Place{name:'"+this.NewPlace.EndPlace+"',x:0.1,y:0.1})"+
                        "CREATE (ps)<-[:DISTANCE {km:"+this.NewPlace.Distance+"}]-(pe) "+
                        "CREATE (ps)-[:DISTANCE {km:"+this.NewPlace.Distance+"}]->(pe) "+
                        "RETURN ps,pe")
                    }else if(this.ChackNewStartPlace && this.ChackNewEndPlace){
                        let CheckRelation = await this.SelectQuery("CHECK_RELATION","MATCH (ps:Place {name: '"+this.NewPlace.StartPlace+"'})-[rel:DISTANCE]-(pe:Place {name: '"+this.NewPlace.EndPlace+"'}) "+
                        "RETURN rel")

                        if(CheckRelation) {
                            this.SelectQuery("ADD","MATCH (ps:Place {name: '"+this.NewPlace.StartPlace+"'})-[rel:DISTANCE]-(pe:Place {name: '"+this.NewPlace.EndPlace+"'}) "+
                            "SET rel.km = "+this.NewPlace.Distance+" "+
                            "RETURN rel")
                        }else{
                            this.SelectQuery("ADD","MATCH (ps:Place {name: '"+this.NewPlace.StartPlace+"'}),(pe:Place {name: '"+this.NewPlace.EndPlace+"'}) "+
                            "CREATE (ps)<-[:DISTANCE {km:"+this.NewPlace.Distance+"}]-(pe) "+
                            "CREATE (ps)-[:DISTANCE {km:"+this.NewPlace.Distance+"}]->(pe) "+
                            "RETURN ps,pe")
                        }
                    }
               }else {
                   alert("Wprowadź co najmniej miejsce startowe lub dwa różne");
                }
            }
        },
        async RefreshList(){
            this.SelectQuery("SELECT","MATCH (Place1:Place)<-[Distance:DISTANCE]-(Place2:Place) RETURN Place1,Distance,Place2")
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
                        this.$root.$refs.PathFinder.RefreshList()
                    } 
                    else if(type == "SELECT"){
                        this.SelectList = [];
                        this.AllNodes = [];
                        this.ToSelectList(res);
                        this.SelectQuery("SELECT_SINGLE","MATCH (p:Place) WHERE NOT (p)-[:DISTANCE]-(:Place) RETURN p")
                    }else if(type == "SELECT_SINGLE"){
                        this.ToSelectList(res);
                    }
                    else if(type == "EXISTS"){
                        resolve(!res.records[0]._fields[0]);
                    }else if(type == "CHECK_RELATION"){
                        resolve(res.records.length>0 ? true : false);
                    }
                })
                .then(() => {
                    session.close()
                })
            });
        },
        toast(toaster, append = false,mes,title) {
            this.counter++
            this.$bvToast.toast(mes, {
            title: title,
            toaster: toaster,
            solid: true,
            appendToast: append
            })
        },
    }
}
</script>

<style>
.AddInputs{
    text-align: left;
}

.HrStyle{
    border: 0;
    height: 1px;
    background-image: linear-gradient(to right, rgba(0, 0, 0, 0), rgba(111, 121, 156, 0.75), rgba(0, 0, 0, 0));
}
</style>
<template>
<div class="containerBoard">

  <div>
    <b-button v-b-modal.my-modal>Launch demo modal</b-button>

    <b-modal ref="my-modal" title="Edycja" hide-footer>
      <p class="my-4">Edycja</p>
    <div v-if="checkSelectedType()">
      <h3>DYSTANS od: {{selectedElementObject.from}} 
      do: {{selectedElementObject.to}} 
      </h3>
      <b-form-input type="number" min="1" step="1" v-model="selectedElementObject.distance" size="sm" ></b-form-input>
    </div>
    <div v-else>
      <b-form-input type="text" v-model="selectedElementObject.id" size="sm" ></b-form-input>
    </div>
    <hr/>
    <b-button @click="UpdateSelected()" variant="primary w-100">Edytuj</b-button>
    </b-modal>
  </div>

  <screen ref="screen" >
    <edge v-for="edge in graph.edges" :data="edge" :nodes="graph.nodes" :key="edge.id" :class="[searchEdgeList(edge.id) ? 'pathEdgeColor':'']" >
    </edge>

    <node v-for="node in graph.nodes" :data="node" :key="node.id">
      <div @click="SelectElement(node)" 
      :class="[selectedElement.id === node.id? 'nodeSize borderGreen' : 'nodeSize ', 
      searchPathList(node.id)? 'pathColor' : '' , 
      search(node.id)? 'selectedNode' : '']">
        {{node.id}}
      </div>
    </node>

    <v-label 
        v-for="(edge, i) in labelList"
        :key="i"
        :edge="edge"
        :perc="parseInt(perc)"
        :offset="{x: parseInt(offsetX), y: parseInt(offsetY)}"
        :align="align"
        :rotate="rotate"
        :connector="connector"
        :useDrag="true"
        ref="label"
        >
          <div @click="SelectElement(edge)"  :class="[searchEdgeList(edge.id) ? 'pathLableColor label':'label', selectedElement.id === edge.id? 'borderGreen' : '']">km:{{edge.distance}}</div>
    </v-label>
  </screen>
</div>
</template>

<script>


import graph from 'vnodes/src/graph'
import Screen from 'vnodes/src/components/Screen.vue'
import Node from 'vnodes/src/components/Node.vue'
import Edge from 'vnodes/src/components/Edge.vue'
import VLabel from 'vnodes/src/components/Label.vue'


export default {
    props: {
            AllNodes: {
                type: Array
            },
            SearchValue:{
              type: String
            }
        },
    components: {
      Screen,
      Node,
      Edge,
      VLabel,
    },
    data () {
      return {
        graph: new graph(),
        perc: 50,
        offsetX: 0,
        offsetY: 0,
        align: 'center',
        rotate: false,
        connector: true,

        selectedElementObject:{
          id:null
        },
        selectedElement: {
          id:null,
          edit:false
          },

        labelList:[],

        test: true,

        Path:{
          PathList:[],
          PathEdgesList:[]
        },
        FirstLoad:false
      }
    },
    computed:{
      
    },
    watch:{
      async AllNodes(){
        await this.graph.reset();
          if(this.AllNodes !== null){
            this.AllNodes.forEach(x => {
                this.graph.createNode({
                  id: x.Name,
                  x: x.x,
                  y: x.y
                })
            });

            this.AllNodes.forEach(x => {
                x.Relation.forEach(y => {
                    this.graph.createEdge({
                      from: x.Name,
                      to: y.Place,
                      distance: y.Distance,
                      type: 'smooth',
                    })
              })
            })

            console.log("Graph: ",this.graph)
            this.listLabels();
          }
           if(!this.FirstLoad){
              this.ZoomAllNodes();
              this.FirstLoad = true;
           } 
        }
      },
    created () {
      this.$root.$refs.GraphBoard = this;
    },
    methods: {
      SelectedElmentClear(){
        this.selectedElement = {
          id:null,
          edit:false
          },
        this.selectedElementObject = {
          id:null
        }
      },
      async Validation(){
        let elementType = await this.checkSelectedType();
        if(elementType == false){
          let checkker = await this.SelectQuery("EXISTS","match (p:Place{name:'"+this.selectedElementObject.id+"'}) WITH COUNT(p) > 0  as node_exists RETURN node_exists")
          console.log("Validation: ",checkker,this.selectedElementObject.id)
          return !checkker
        }else if(elementType == true){
          return true
        }else return false
      },
      search(nodeId){
        return  this.SearchValue !== "" ? nodeId.toLowerCase().includes(this.SearchValue.toLowerCase()) ? true : false :false
      },
      searchPathList(nodeId){
        if(this.Path !== undefined) return this.Path.PathList.length > 0 ? this.Path.PathList.some(x => x === nodeId) ? true : false : false
        else return false
      },
      searchEdgeList(EdgeId){
        return this.Path !== undefined ? this.Path.PathEdgesList.some(x => x === EdgeId) : false
      },
      SaveGraph: function(){
        this.graph.nodes.forEach(x=>{
          this.SelectQuery('SAVE',"MATCH (p:Place {name: '"+x.id+"'}) SET p.x = "+x.x+",p.y = "+x.y+" RETURN p")
        })
      },
      checkSelectedType: function(){
        let checker = this.selectedElementObject.id !== null ? this.selectedElementObject.id.includes('@') ? true : false : null // true-label // false-node // null nothing
        console.log("Selected type: ",checker)
        return checker
      },
      listLabels(){

        let tempList = []
        this.graph.edges.forEach(x=> {
          if(!tempList.some(y=>y.from === x.to && y.to === x.from)){
            tempList.push(x);
          }
        })
        this.labelList = tempList
      },
      SetPathList: function(list){
        this.Path.PathEdgesList = []
        this.Path.PathList = []
        this.Path.PathList = list
        for(let i=0;i<list.length-1;i++){
          this.Path.PathEdgesList.push(list[i]+'@'+list[i+1])
          this.Path.PathEdgesList.push(list[i+1]+'@'+list[i])
        }
        console.log("this is Pth List GRAPH" , list , this.Path.PathEdgesList)
      },
      SelectElement(element){
        if(this.selectedElement.id == element.id){
           this.selectedElement.id = null
           this.selectedElementObject = {id:null}
        }else{
          this.selectedElement.id = element.id
          this.selectedElementObject = Object.assign({}, element);
        }
        console.log("SELECTED ELEMNET: ",element)
      },
      EditSelected(){
        this.$refs['my-modal'].show()
      },
      async UpdateSelected(){
        let checker = await this.Validation();
        console.log("UPDATE SELECTED: ",checker)
        if(checker){
          if(await this.checkSelectedType()){
            this.SelectQuery("ADD","MATCH (ps:Place {name: '"+this.selectedElementObject.from+"'})-[rel:DISTANCE]-(pe:Place {name: '"+this.selectedElementObject.to+"'}) "+
                            "SET rel.km = "+this.selectedElementObject.distance+" "+
                            "RETURN rel")
          }else{
            this.SelectQuery("ADD","match (p:Place{name:'"+this.selectedElement.id+"'}) set p.name = '"+this.selectedElementObject.id+"'")
          }
          this.$refs['my-modal'].hide()
          this.Path = {
            PathList:[],
            PathEdgesList:[]
          }
          await this.listLabels()
        }else{
          alert("niepoprawne dane")
        }
        
      },
      RemoveNode(){
        let checker = this.checkSelectedType()
        console.log("------",checker)
        if(!checker){
          this.SelectQuery('REMOVE',"match (p:Place{name:'"+this.selectedElement.id+"'}) detach delete p")
        }else{
          this.SelectQuery('REMOVE',"match (ps:Place{name:'"+this.selectedElementObject.from+"'})-[d:DISTANCE]-(pe:Place{name:'"+this.selectedElementObject.to+"'}) delete d")
        }
        this.SelectedElmentClear()
      },
      async SelectQuery(type,query) {
          const session = this.$neo4j.getSession()
          return new Promise(resolve => {
              session.run(query)
              .then(res => {
                  console.log("Query: "+type+"  ", res)
                  if(type == 'SAVE'){
                    console.log('SAVED');
                  }else if(type == "ADD"){
                    this.$root.$refs.AddCity.RefreshList()
                    this.$root.$refs.PathFinder.RefreshList()
                  }else if(type == "REMOVE"){
                    this.$root.$refs.AddCity.RefreshList()
                    this.$root.$refs.PathFinder.RefreshList()
                  }else if(type == "EXISTS"){
                    console.log("VALIDDD ",res.records[0]._fields[0])
                    resolve(res.records[0]._fields[0])
                  }
              })
              .then(() => {
                  session.close()
              })
          });
      },
      ZoomAllNodes(){
        this.test = !this.test
        this.$nextTick(() => {
          this.$refs.screen.zoomNodes(this.graph.nodes)
        })
      },
      resizeLabel() {
        this.$refs.label.$refs.node.fitContent()
      },
      onDrag (d) {
        this.offsetX += d.x || 0
        this.offsetY += d.y || 0
        this.offsetX = Math.max(Math.min(this.offsetX, 100), -100)
        this.offsetY = Math.max(Math.min(this.offsetY, 100), -100)
      }
    },
  }

</script>

<style>

.containerBoard{
  height: 100vh;
}

.nodeSize{
  min-height: 50px;
  min-width: 50px;
  line-height: 50px;
  padding: 4px;
  text-align: center;
  cursor: pointer;
}

.label{
  min-height: 20px;
  min-width: 40px;
  line-height: 20px;
  text-align: center;
  padding: 3px;
  font-size: 10px;
  cursor: pointer;
}

.borderGreen{
  border: solid 2px rgb(13, 171, 245) !important;
  border-radius: 5px;
}

.selectedNode{
  background-color: rgba(243, 220, 12, 0.76);
  border: solid 3px rgba(243, 220, 12, 0.76);
  border-radius: 5px;
}

.pathColor{
  background-color: rgba(236, 33, 159, 0.76);
  border-radius: 5px;
}

.pathLableColor{
  border: solid 2px rgba(236, 33, 159, 0.76);
  border-radius: 5px;
}

.pathEdgeColor{
  stroke: rgba(236, 33, 159, 0.76) !important;
}


</style>
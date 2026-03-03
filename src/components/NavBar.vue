<template>
  <div>
  <b-navbar class="fixed-top" toggleable="lg" type="dark" variant="dark">
    <b-navbar-brand href="#">Electron</b-navbar-brand>
    <b-navbar-toggle target="nav-collapse"></b-navbar-toggle>

    <b-collapse id="nav-collapse" is-nav>
      <b-nav-form class="ml-5">
        <b-button variant="outline-info" v-b-toggle.sidebar-variant2 size="sm" >Wyszukaj ścieżkę</b-button>
        <b-button v-if="Admin" class="ml-3" variant="outline-primary" v-b-toggle.sidebar-variant size="sm" >Dodaj</b-button>
        <b-button v-if="Admin" class="ml-3" variant="outline-success" @click="SaveGraph" size="sm" >Zapisz układ</b-button>
        <b-button v-if="Admin" class="ml-3" variant="outline-danger" @click="RemoveNode" size="sm" >Usuń zaznaczony</b-button>
        <b-button class="ml-3" variant="outline-secondary" @click="ZoomNode" size="sm" >Zoom Nodes</b-button>
        <b-button v-if="Admin" class="ml-3" variant="outline-warning" @click="EditSelected" size="sm" >Edytuj zaznaczone</b-button>
      </b-nav-form>

      <!-- Right aligned nav items -->
      <b-navbar-nav class="ml-auto">
         <div class="admin mr-2">
            <div v-if="Admin" class="mr-1">Administrator</div>
            <div v-else class="mr-1">User</div>
          </div>
        <b-nav-form>
          <b-form-input size="sm" class="mr-sm-2" placeholder="Search" @keyup="$emit('SearchData',Search)" v-model="Search"></b-form-input>
        </b-nav-form>

        <b-form-checkbox v-model="Admin" name="check-button" switch> 
        </b-form-checkbox>
      </b-navbar-nav>
    </b-collapse>
  </b-navbar>
</div>
</template>

<script>
export default {
    data(){
        return{
          Search: null,
          ToogleAdd: false,
          TooglePath: false,
          Admin:false,
        }
    },
    methods:{
      Toogler(type){
        console.log("ADD:",this.ToogleAdd," PATH:",this.TooglePath)
        if(type == "ADD"){
          console.log("asdasd")
          this.$root.$refs.AddCity.SidebarAddVisible = !this.$root.$refs.AddCity.SidebarAddVisible
        }  
        if(type == "PATH"){
          this.ToogleAdd = false
          this.TooglePath = !this.TooglePath
        }
      },
      EditSelected(){
        this.$root.$refs.GraphBoard.EditSelected()
      },
      SaveGraph(){
        this.$root.$refs.GraphBoard.SaveGraph()
      },
      RemoveNode(){
        this.$root.$refs.GraphBoard.RemoveNode()
      },
      ZoomNode(){
        this.$root.$refs.GraphBoard.ZoomAllNodes()
      }
    }
}
</script>

<style>
.admin{
  color: aliceblue;
}

</style>
  <!-- row starts -->
   <div class="row" style="margin-top: 15px;" *ngIf="selectProject !='false'">
      <table class="table table-bordered">
         <thead>
            <tr>
               <th><i class="fa fa-star"  style="font-size:21px" aria-hidden="true"></i></th>
               <th *ngFor="let bname of productfieldname">{{bname.name}}</th>
            </tr>
         </thead>
         <tbody>
           <tr *ngFor="let val of productfieldvalue; let i = index">
               <td ><input type="radio" name="row_id" (change)="checkValueProject(8)"/></td>
               <td *ngFor="let pname of productfieldname">{{val[pname.name].value}}</td>
            </tr>
         </tbody>
      </table>
   </div>
   <!-- row ends -->


  selectedProject(data) {
    
        data[0].project_fields.forEach((field, index) => {
           this.productfieldname.push({name:field.badge_field.name});
           field.values.forEach((item,index) => {
                 
                  let ind;
                  if(this.productfieldvalue.length) {
                    ind = this.productfieldvalue.findIndex( value =>  item.row_id == value.name.row_id );
                  }
                  if( (ind < 0) || (typeof ind === 'undefined') ) {
                       let obj = {};
                       obj[field.badge_field.name] = { id: item.id, value: item.value, row_id:item.row_id };
                       this.productfieldvalue.push(obj);
                  }
                  else {
                    this.productfieldvalue[ind][field.badge_field.name] = { id: item.id, value: item.value, row_id:item.row_id };
                    
                  }
          });
      });
      
    }
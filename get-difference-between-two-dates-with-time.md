 **Get difference between datetime**
    
      const dateStart = ["2020-12-15", "12:07"];
      const dateEnd = ["2020-12-16", "12:07"];
      var now = moment(dateStart).format("DD/MM/YYYY HH:mm");
      var then = moment(dateEnd).format("DD/MM/YYYY HH:mm");
      var ms = moment(then, "DD/MM/YYYY HH:mm").diff(moment(now, "DD/MM/YYYY HH:mm"));
      var d: any = moment.duration(ms);
      let mint = d._milliseconds / 60000;
      var hourDifference = Math.round(mint / 60);

**Compare two dates with JavaScript**

      const dateStart = "2020-12-15 12:07:00";
      const current = moment().format('YYYY-MM-DD HH:mm:ss');
      if (dateStart  < current) {
             true
      } else { 
            false
      }

**Get full month from date**

     const s = "2020-12-15 12:07";
     const dateOneObj = new Date(s);
     const smonth = dateOneObj.toLocaleString('default', { month: 'long' });


**making unique array of lat and lng**

` var flags = [], output = [], l = Data.length, i;`
       `for (i = 0; i < l; i++) {`
        `if (flags[Data[i].Latitudes]) continue;`
         `flags[Data[i].Latitudes] = true;`
         `output.push(Data[i]);`
      `}`
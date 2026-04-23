<h1>Celsius to Fahrenheit</h1>
<script>
    let celsius=$state();
    let display=$derived.by(()=>{
        if(!celsius)
        {
           return null; 
        }
        else
        {
            return (celsius*1.8) + 32;
        }
        
    });
    
</script>

<div style="marginTop:120px; display: flex; gap:40px;">
<h3>Enter Celsius value</h3>
<input type="number" bind:value={celsius}>
</div>

<h1>{display}</h1>
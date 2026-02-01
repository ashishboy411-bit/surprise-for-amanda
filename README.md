<audio id="proposalMusic" src="romantic-song.mp3" preload="auto"></audio>

<script>
    // ... inside your existing script ...
    const music = document.getElementById('proposalMusic');

    const showSuccess = () => {
        mainContent.style.display = 'none';
        celebration.style.display = 'block';
        
        // This starts the music!
        music.play().catch(error => {
            console.log("Browser blocked autoplay. Music will start after a click.");
        });
    };

    yesBtn.addEventListener('click', showSuccess);
    
    // If the 10-second timer hits, we show the rose. 
    // Note: Music might still need a click to play if she hasn't touched the page yet.
    setTimeout(showSuccess, 10000);
</script>

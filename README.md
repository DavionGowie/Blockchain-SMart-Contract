# Blockchain-SMart-Contract
music investment rights purchase and download purchase 
// Contract address - replace with deployed address
const CONTRACT_ADDRESS = "0xYourDeployedContractAddress";

// ABI
const CONTRACT_ABI = [
    "function addSongFromSpotify(string memory _title, string memory _artist, string memory _spotifyId, uint _downloadPrice, uint _fullRightsPrice) public",
    "function createInvestmentToken(uint _songId, string memory _tokenName, string memory _tokenSymbol) public",
    "function buyDownloadRights(uint _songId) public payable",
    "function investInSong(uint _songId, uint _tokenAmount) public payable",
    "function buyFullRights(uint _songId) public payable",
    "function getSong(uint _songId) public view returns (uint, string memory, string memory, string memory, address, uint, uint, address, bool)",
    "function hasDownloadRights(address _user, uint _songId) public view returns (bool)",
    "function songs(uint) public view returns (uint, string memory, address, uint)"
];

async function buyDownloadRights(songId) {
    if (!window.userWallet) {
        alert("Please connect your wallet first");
        return;
    }

    try {
        const provider = new ethers.BrowserProvider(window.ethereum);
        const signer = await provider.getSigner();
        const contract = new ethers.Contract(CONTRACT_ADDRESS, CONTRACT_ABI, signer);

        // Get song price from contract
        const song = await contract.getSong(songId);
        const price = song[5]; // downloadPrice

        // Send transaction
        const tx = await contract.buyDownloadRights(songId, { value: price });
        await tx.wait();

        // Record purchase in backend
        await fetch("http://127.0.0.1:5000/buy", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                song_id: songId,
                wallet: window.userWallet,
                tx_hash: tx.hash,
                type: "download"
            })
        });

        document.getElementById("status").innerText = `Download rights purchased for song ${songId}. Tx: ${tx.hash}`;
    } catch (error) {
        console.error("Error buying download rights:", error);
        document.getElementById("status").innerText = "Purchase failed: " + error.message;
    }
}

async function investInSong(songId, tokenAmount) {
    if (!window.userWallet) {
        alert("Please connect your wallet first");
        return;
    }

    try {
        const provider = new ethers.BrowserProvider(window.ethereum);
        const signer = await provider.getSigner();
        const contract = new ethers.Contract(CONTRACT_ADDRESS, CONTRACT_ABI, signer);

        // Calculate investment cost (1 AVAX per token)
        const cost = ethers.parseEther(tokenAmount.toString());

        // Send transaction
        const tx = await contract.investInSong(songId, tokenAmount, { value: cost });
        await tx.wait();

        // Record purchase in backend
        await fetch("http://127.0.0.1:5000/buy", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                song_id: songId,
                wallet: window.userWallet,
                tx_hash: tx.hash,
                type: "invest",
                amount: tokenAmount
            })
        });

        document.getElementById("status").innerText = `Invested ${tokenAmount} tokens in song ${songId}. Tx: ${tx.hash}`;
    } catch (error) {
        console.error("Error investing:", error);
        document.getElementById("status").innerText = "Investment failed: " + error.message;
    }
}

async function buyFullRights(songId) {
    if (!window.userWallet) {
        alert("Please connect your wallet first");
        return;
    }

    try {
        const provider = new ethers.BrowserProvider(window.ethereum);
        const signer = await provider.getSigner();
        const contract = new ethers.Contract(CONTRACT_ADDRESS, CONTRACT_ABI, signer);

        // Get song price from contract
        const song = await contract.getSong(songId);
        const price = song[6]; // fullRightsPrice

        // Send transaction
        const tx = await contract.buyFullRights(songId, { value: price });
        await tx.wait();

        // Record purchase in backend
        await fetch("http://127.0.0.1:5000/buy", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                song_id: songId,
                wallet: window.userWallet,
                tx_hash: tx.hash,
                type: "rights"
            })
        });

        document.getElementById("status").innerText = `Full rights purchased for song ${songId}. Tx: ${tx.hash}`;
    } catch (error) {
        console.error("Error buying rights:", error);
        document.getElementById("status").innerText = "Purchase failed: " + error.message;
    }
}



SPOTIFY_CLIENT_ID=your_actual_client_id
SPOTIFY_CLIENT_SECRET=your_actual_client_secret


// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SmartMusic {

    struct Song {
        uint id;
        string title;
        address owner;
        uint price;
    }

    mapping(uint => Song) public songs;

    function buySong(uint _id) public payable {
        Song memory song = songs[_id];
        require(msg.value >= song.price, "Not enough AVAX");

        payable(song.owner).transfer(msg.value);
        songs[_id].owner = msg.sender;
    }
}

struct Track {
    string title;
    address artist;
    uint totalShares;
    uint pricePerShare;
}

mapping(uint => Track) public tracks;
mapping(uint => mapping(address => uint)) public ownership;


Flask==2.3.3
Flask-CORS==4.0.0
requests==2.31.0
web3==6.11.3
pymongo==4.6.0
python-dotenv==1.0.0


# Blockchain Music Platform Setup Guide

## Overview
This platform allows fans to discover songs from Spotify and purchase different types of rights using blockchain technology on Avalanche.

## Features
- Spotify song search and discovery
- Download rights purchase (0.01 AVAX)
- Song investment via ERC20 tokens (1 AVAX per token)
- Full rights purchase (1000+ AVAX)
- Decentralized ownership tracking

## Prerequisites
- Node.js and npm
- Python 3.x with Flask
- MetaMask or compatible Web3 wallet
- Avalanche wallet with AVAX

## Setup Steps

### 1. Spotify API Setup
1. Go to [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Create a new app
3. Note your Client ID and Client Secret
4. Set environment variables:
   ```bash
   export SPOTIFY_CLIENT_ID="your_client_id"
   export SPOTIFY_CLIENT_SECRET="your_client_secret"
   ```

### 2. Smart Contract Deployment
1. Add your Avalanche private key to `hardhat.config.js`:
   ```javascript
   avalanche: {
     url: "https://api.avax.network/ext/bc/C/rpc",
     accounts: ["0xYOUR_PRIVATE_KEY"]
   }
   ```

2. Deploy the contract:
   ```bash
   npx hardhat run scripts/deploy.js --network avalanche
   ```

3. Note the deployed contract address and update it in `wallet.js`

4. Create investment tokens for songs:
   ```bash
   npx hardhat run scripts/addSongs.js --network avalanche
   ```

### 3. Backend Setup
1. Install Python dependencies:
   ```bash
   pip install flask flask-cors web3 requests
   ```

2. Set Spotify environment variables

3. Run the backend:
   ```bash
   python app.py
   ```

### 4. Frontend Setup
1. Open `index.html` in a web browser
2. Connect your MetaMask wallet
3. Search for songs using the Spotify search
4. Purchase rights using the different buttons

## Contract Functions

### Song Management
- `addSongFromSpotify()` - Add songs from Spotify metadata
- `createInvestmentToken()` - Create ERC20 tokens for song investment

### Purchase Types
- `buyDownloadRights()` - One-time download access (0.01 AVAX)
- `investInSong()` - Buy investment tokens (1 AVAX per token)
- `buyFullRights()` - Purchase complete ownership (1000+ AVAX)

### Queries
- `getSong()` - Get song details
- `hasDownloadRights()` - Check if user owns download rights

## Security Notes
- Never commit private keys to version control
- Use environment variables for API keys
- Test on Avalanche Fuji testnet before mainnet
- Backend handles Spotify API calls securely

## Future Enhancements
- IPFS integration for actual music file storage
- Royalty distribution automation
- Multi-signature governance for rights changes
- NFT integration for collectible song ownership





<!doctype html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="description" content="Web3 Music App: browse, play, buy, and download music with blockchain integration.">
        <link rel="stylesheet" type="text/css" href="css/main.css">
        <script src="https://cdn.jsdelivr.net/npm/ethers@6.7.0/dist/ethers.umd.min.js" defer></script>
        <script src="app.js" defer></script>
        <title>Blochchain | Smart_Music | Live Chatroom</title>
    </head> 
    
    <body>
        <header>
            <div id="Logo">
                <img src="img/blochchain-music-smart.jpeg">
                <h2>BlockChain | Music-Smart</h2>
            </div>
            <nav>
                <div id="nav">
                    <ul>
                        <li><a href="/index.html">Browse</a></li>
                        <li><a href="/analysis.html">Analysis</a></li>
                        <li><a href="/chatroom.html">Chatroom</a></li>
                        <li><a href="/Profile.html">Profile</a></li>
                        <li><a href="/login.html">Login</a></li>
                        <li><a href="/logout.html">Logout</a></li>
                    </ul>
                    
                </div>
            </nav>
                <div>
                    <button id="connectBtn">Connect Wallet</button>
                         <p id="walletAddress"></p>
                </div>
        </header>
    <section id="banner">
            <div id="br">
                <H4>Here is your music Hub | Stream your music here</H4>
                    <p>Welcome back to your personal music hub. Enjoy seamless playback 
                        <br>with your currently playing track while exploring your full </br>
                         library of songs, albums, artists, and playlists. Access your downloads
                         <Br> anytime and stay connected to your favorite music in one place. </br>
                         <br>Your profile is designed to give you full control, easy navigation, 
                         </br> and a smooth listening experience tailored just for you.
                    </p>
            </div>
            <div id="bpic">
                <img src="img/music-imagery-dark-colour.jpg">
            </div>
    
        </section>

                        
      

       
        <section class="search-section">
            <div style="display: flex; flex-direction: column; align-items: center; justify-content: center;">
                <h2 style="text-align: center; margin-bottom: 12px;">Spotify Song Search</h2>
                <div class="search-container" style="display: flex; gap: 8px; justify-content: center; align-items: center;">
                    <input type="text" id="spotifySearch" placeholder="Search for songs...">
                    <button onclick="searchSpotify()">Search</button>
                    <button id="initSpotifyBtn" type="button">Initialize Spotify</button>
                </div>
                <p id="spotifyStatus" class="spotify-status" style="text-align: center;">Spotify status: not initialized</p>
            </div>
            <div id="searchResults"></div>
        </section>

        <section class="spotify-artist-section">
            <h2>Spotify Artist Content</h2>
            <div class="search-container">
                <input type="text" id="spotifyArtistSearch" placeholder="Spotify artist name or ID">
                <button id="connectSpotifyArtistBtn">Connect Spotify for Artists</button>
            </div>
            <div id="artistSpotifySongs"></div>
        </section>

       

        <section class="spotify-section">
        <h2>Listen & Invest in This Track</h2>

        <div class="spotify-container">
            <iframe 
            class="spotify-iframe"
            title="Spotify track embed"
            src="https://open.spotify.com/embed/track/11dFghVXANMlKmJXsNCbNl" 
            width="300" 
            height="380" 
            frameborder="0"
            allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">
            </iframe>
        </div>

        <div class="invest-section">
            <p>Support the artist in different ways:</p>
            <button onclick="buyDownloadRights(1)">
             Buy Download Rights 🎵 (0.01 AVAX)
            </button>

            <button onclick="investInSong(1, 100)">
             Invest in Song 💰 (100 tokens for 100 AVAX)
            </button>

            <button onclick="buyFullRights(1)">
             Buy Full Rights 👑 (1000 AVAX)
            </button>

            <p id="status"></p>
        </div>
        
     </section>
    
        <section id="contact">
          <aside class="sidebar">
        <h2>Library</h2>
        <ul>
            <li>🎵 Songs</li>
            <li>📀 Albums</li>
            <li>🎤 Artists</li>
            <li>📁 Playlists</li>
        </ul>
          </aside>
        </section>

        <section>
        <h1>My Music Library 🎧</h1>
        <div class="library-controls">
            <button id="loadLibraryBtn">Load My Songs</button>
            <button id="loadArtistsBtn">View Artists</button>
            <button id="loadInvestmentsBtn">View Investments</button>
            <button type="button" onclick="document.getElementById('downloadedSongsSection').scrollIntoView({ behavior: 'smooth' });">Downloaded Songs</button>
            <button type="button" onclick="document.getElementById('downloadedAlbumsSection').scrollIntoView({ behavior: 'smooth' });">Downloaded Albums</button>
        </div>
        <div id="library"></div>
        <div id="investmentSection">
            <h2>My Investments</h2>
            <div id="investmentList"></div>
        </div>
        <div class="downloaded-songs" id="downloadedSongsSection">
            <h2>Downloaded Songs</h2>
            <div class="card">
                <h3>Downloaded Track 1</h3>
                <p>Artist A</p>
                <button>▶ Play</button>
                <button onclick="downloadItem('Downloaded Track 1', 'song')">📥 Download</button>
            </div>
            <div class="card">
                <h3>Downloaded Track 2</h3>
                <p>Artist B</p>
                <button>▶ Play</button>
                <button onclick="downloadItem('Downloaded Track 2', 'song')">📥 Download</button>
            </div>
        </div>
        <div class="downloaded-albums" id="downloadedAlbumsSection">
            <h2>Downloaded Albums</h2>
            <div class="card">
                <h3>Album One</h3>
                <p>Artist A</p>
                <button onclick="playAlbum('Album One')">▶ Play Album</button>
                <button onclick="downloadItem('Album One', 'album')">📥 Download Album</button>
            </div>
            <div class="card">
                <h3>Album Two</h3>
                <p>Artist B</p>
                <button onclick="playAlbum('Album Two')">▶ Play Album</button>
                <button onclick="downloadItem('Album Two', 'album')">📥 Download Album</button>
            </div>
        </div>
        <div class="playlist-creator">
            <h2>Create Your Download Playlist</h2>
            <input type="text" id="profilePlaylistName" placeholder="Playlist name" />
            <button type="button" onclick="createDownloadPlaylist('profilePlaylistName', 'profilePlaylistOutput')">Create Playlist</button>
            <div id="profilePlaylistOutput"></div>
        </div>
        </section>


         <section class="registration-section">
            <h2>Song Registration for PRS / CAE / IPI / SESAC / ASCAP / BMI Pro</h2>
            <div class="registration-wrapper">
                <div class="registration-card">
                    <form id="songRegistrationForm">
                        <div class="registration-row">
                            <label for="songTitle">Song Title <span style="color:red">*</span></label>
                            <input id="songTitle" name="songTitle" type="text" placeholder="Song title" required>
                        </div>
                        <div class="registration-row">
                            <label for="songFile">Upload Song File (mp3 or wav) <span style="color:red">*</span></label>
                            <input id="songFile" name="songFile" type="file" accept="audio/mp3,audio/wav" required>
                        </div>
                        <div class="registration-row">
                            <label>Artist Name <span style="color:red">*</span></label>
                            <div id="artistsContainer" class="multi-input-group">
                                <div class="multi-input-row">
                                    <input class="artist-input" type="text" placeholder="Artist name" required>
                                </div>
                            </div>

                            <label>Songwriter Names <span style="color:red">*</span></label>
                            <div id="writersContainer" class="multi-input-group">
                                <div class="multi-input-row">
                                    <input class="writer-first" type="text" placeholder="First name" required>
                                    <input class="writer-middle" type="text" placeholder="Middle name">
                                    <input class="writer-last" type="text" placeholder="Last name" required>
                                    <input class="writer-share" type="number" placeholder="Share %" min="0" max="100" required>
                                    <button type="button" class="remove-row-btn">Delete</button>
                                </div>
                            </div>
                            <button type="button" id="addWriterBtn" class="lookup-button" style="margin-top:10px;">Add Songwriter</button>
                            <p class="field-note">Split share must total 100% across all songwriters.</p>
                        </div>
                        <div class="registration-row">

                        </div>
                        <div class="registration-row">
                            <label for="collectionSociety">Collection Society <span style="color:red">*</span></label>
                            <select id="collectionSociety" name="collectionSociety" required>
                                <option value="" disabled selected>Select society</option>
                                <option value="PRS">PRS for Music</option>
                                <option value="SESAC">SESAC</option>
                                <option value="ASCAP">ASCAP</option>
                                <option value="BMI Pro">BMI Pro</option>
                                <option value="Other">Other</option>
                            </select>
                        </div>
                        <div class="registration-row">
                            <label for="caeIpi">CAE / IPI Number <span style="color:red">*</span></label>
                            <input id="caeIpi" name="caeIpi" type="text" placeholder="CAE / IPI number" required>
                        </div>
                        <div class="registration-row">
                            <label for="isrc">ISRC Code</label>
                            <input id="isrc" name="isrc" type="text" placeholder="ISRC code" required>
                        </div>
                        <div class="registration-row">
                            <label for="publisher">Publisher / Label</label>
                            <input id="publisher" name="publisher" type="text" placeholder="Publisher or label name">
                        </div>
                        <button type="submit">Register Song</button>
                        <p id="registrationStatus" class="registration-status"></p>
                    </form>
                </div>
                <div class="registration-card registration-info">
                    <h3>Why register your song?</h3>
                    <p>Registering your song with PRS for Music helps protect your rights and ensure you receive royalties from performances and streams.</p>
                    <ul>
                        <li>Use your CAE/IPI to identify yourself as the composer/author.</li>
                        <li>Include ISRC for the track to track usage across platforms.</li>
                        <li>Registering properly improves rights management and payment accuracy.</li>
                        <li><b>Now with IPFS:</b> Your song metadata is stored on the decentralized IPFS network. After registration, you will see the IPFS CID (hash) for your song's metadata.</li>
                    </ul>
                </div>
            </div>
            <div class="lookup-action">
                <a href="admin_login.html" class="lookup-button">Admin Panel</a>
            </div>
        </section>


        <section id="admin-contact" style="margin: 40px auto; max-width: 600px; background: #f9f9f9; border-radius: 8px; padding: 24px; box-shadow: 0 2px 8px rgba(0,0,0,0.04);">
                <!-- Wallet required message removed -->
            <h2>Contact Admin</h2>
            <form id="adminContactForm">
                <div style="margin-bottom: 12px;">
                    <label for="adminName">Your Name <span style="color:red">*</span></label><br>
                    <input type="text" id="adminName" name="adminName" required style="width: 100%; padding: 8px;">
                </div>
                <div style="margin-bottom: 12px;">
                    <label for="adminEmail">Your Email <span style="color:red">*</span></label><br>
                    <input type="email" id="adminEmail" name="adminEmail" required style="width: 100%; padding: 8px;">
                </div>
                <div style="margin-bottom: 12px;">
                    <label for="adminMessage">Message <span style="color:red">*</span></label><br>
                    <textarea id="adminMessage" name="adminMessage" rows="4" required style="width: 100%; padding: 8px;"></textarea>
                </div>
                <button type="submit" style="padding: 10px 24px; background: #222; color: #fff; border: none; border-radius: 4px; cursor: pointer;">Send</button>
                <p id="adminContactStatus" style="margin-top: 10px;"></p>
            </form>
        </section>
    
<Footer>
    <div class="footer1">
        <img src="img/blochchain-music-smart.jpeg">
        <h2>davionlg@yahoo.co.uk</h2>
        <p> ** Cricklewood Broadway <br>london NW** *JG <br> Contact No: 07964815118</p>
        <p>copyright &#169; 2026 all right reserve | Singer/ Davion Gowie</p>
     </div>
     <div id="Lsocial">
            <a href="https://www.facebook.com/profile.php?id=100010061956882"><img src="img/fb-logo 011.png"></a>
            <a href="https://www.instagram.com/dsignaturemillionmiles/"><img src="img/Instagram logo.png"></a>
            <a href="https://www.linkedin.com/in/davion-gowie-ba614710a/"><img src="img/linkedin logo.png"></a>
     </div>
</Footer>
        <script>



            const registrationForm = document.getElementById('songRegistrationForm');
            const registrationStatus = document.getElementById('registrationStatus');
            const artistsContainer = document.getElementById('artistsContainer');
            const writersContainer = document.getElementById('writersContainer');
            const addWriterBtn = document.getElementById('addWriterBtn');
            // Spotify Artist Connect
            const connectSpotifyArtistBtn = document.getElementById('connectSpotifyArtistBtn');
            const artistSpotifySongs = document.getElementById('artistSpotifySongs');
            if (connectSpotifyArtistBtn) {
                connectSpotifyArtistBtn.addEventListener('click', async function () {
                    const artistQuery = document.getElementById('spotifyArtistSearch').value;
                    if (!artistQuery) {
                        alert('Enter your Spotify artist name or ID.');
                        return;
                    }
                    artistSpotifySongs.innerHTML = 'Loading...';
                    try {
                        const response = await fetch(`/spotify/artist?artist=${encodeURIComponent(artistQuery)}`);
                        const artistData = await response.json();
                        if (artistData.error) {
                            artistSpotifySongs.innerHTML = `<p>${artistData.error}</p>`;
                            return;
                        }
                        let html = '<h3>Your Published Spotify Songs</h3>';
                        if (artistData.tracks && artistData.tracks.length > 0) {
                            html += '<ul>';
                            artistData.tracks.forEach(track => {
                                html += `<li>${track.name} <button onclick="addSpotifySongToMarketplace('${track.name.replace(/'/g, "\\'")}', '${artistData.name.replace(/'/g, "\\'")}', '${track.external_urls.spotify}')">Add to Marketplace</button></li>`;
                            });
                            html += '</ul>';
                        } else {
                            html += '<p>No published songs found.</p>';
                        }
                        artistSpotifySongs.innerHTML = html;
                    } catch (err) {
                        artistSpotifySongs.innerHTML = '<p>Failed to load Spotify songs.</p>';
                    }
                });
            }

            // Listen & Invest dynamic section
            window.displayListenInvest = function(track) {
                const embedContainer = document.getElementById('spotifyEmbedContainer');
                const investButtons = document.getElementById('investButtonsContainer');
                embedContainer.innerHTML = `<iframe class="spotify-iframe" title="Spotify track embed" src="https://open.spotify.com/embed/track/${track.id}" width="300" height="380" frameborder="0" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"></iframe>`;
                investButtons.innerHTML = `
                    <p>Support the artist in different ways:</p>
                    <button onclick="buyDownloadRights('${track.id}')">Buy Download Rights 🎵 (0.01 AVAX)</button>
                    <button onclick="investInSong('${track.id}', 100)">Invest in Song 💰 (100 tokens for 100 AVAX)</button>
                    <button onclick="buyFullRights('${track.id}')">Buy Full Rights 👑 (1000 AVAX)</button>
                    <p id="status"></p>
                `;
            };

            // Add to Marketplace stub
            window.addSpotifySongToMarketplace = function(title, artist, spotifyUrl) {
                // Extract Spotify track ID from URL
                const match = spotifyUrl.match(/track\/([a-zA-Z0-9]+)/);
                const spotifyId = match ? match[1] : '';
                if (!spotifyId) {
                    alert('Invalid Spotify track URL.');
                    return;
                }
                const wallet = window.userWallet || '';
                if (!wallet) {
                    alert('Connect your wallet first.');
                    return;
                }
                fetch('/marketplace/add_spotify_song', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        title,
                        artist,
                        spotify_id: spotifyId,
                        wallet
                    })
                })
                .then(res => res.json())
                .then(async data => {
                    if (data.success && data.tx) {
                        // Use ethers.js to sign and send the transaction
                        try {
                            const provider = new ethers.BrowserProvider(window.ethereum);
                            const signer = await provider.getSigner();
                            // Remove 'from', 'nonce', 'gas', 'gasPrice' from tx for ethers.js
                            const txData = { ...data.tx };
                            delete txData.from;
                            // ethers.js expects 'gasLimit' instead of 'gas'
                            if (txData.gas) {
                                txData.gasLimit = txData.gas;
                                delete txData.gas;
                            }
                            // Send transaction
                            const txResponse = await signer.sendTransaction(txData);
                            await txResponse.wait();
                            alert('Song added to marketplace! Transaction sent: ' + txResponse.hash);
                        } catch (err) {
                            alert('Wallet transaction failed: ' + (err.message || err));
                        }
                    } else {
                        alert('Failed to add song: ' + (data.error || 'Unknown error'));
                    }
                })
                .catch(() => alert('Failed to add song.'));
            };

            // Patch Spotify search results to allow Listen & Invest
            const origDisplaySearchResults = window.displaySearchResults;
            window.displaySearchResults = function(tracks) {
                const resultsDiv = document.getElementById('searchResults');
                resultsDiv.innerHTML = '';
                if (!tracks || tracks.length === 0) {
                    resultsDiv.innerHTML = '<p>No Spotify tracks found for that query.</p>';
                    return;
                }
                tracks.forEach(track => {
                    const trackDiv = document.createElement('div');
                    trackDiv.className = 'track-result';
                    trackDiv.innerHTML = `
                        <h3>${track.title} - ${track.artist}</h3>
                        <p>Album: ${track.album}</p>
                        ${track.preview_url ? `<audio controls src="${track.preview_url}"></audio>` : ''}
                        <button onclick='displayListenInvest(${JSON.stringify(track)})'>Listen & Invest</button>
                        <button onclick="addToBlockchain('${track.id}', '${track.title.replace(/'/g, "\\'")}', '${track.artist.replace(/'/g, "\\'")}')">Add to Blockchain</button>
                        <a href="${track.external_url}" target="_blank">Listen on Spotify</a>
                    `;
                    resultsDiv.appendChild(trackDiv);
                });
            };

            // Investment section logic (stub)
            document.getElementById('loadInvestmentsBtn')?.addEventListener('click', function() {
                const investmentList = document.getElementById('investmentList');
                investmentList.innerHTML = '<p>Loading investments...</p>';
                // TODO: Fetch and display user's investments from backend/contract
                setTimeout(() => {
                    investmentList.innerHTML = '<p>(Demo) No investments found yet.</p>';
                }, 1000);
            });

            function createWriterRow() {
                const wrapper = document.createElement('div');
                wrapper.className = 'multi-input-row';
                wrapper.innerHTML = `
                    <input class="writer-first" type="text" placeholder="First name" required>
                    <input class="writer-middle" type="text" placeholder="Middle name">
                    <input class="writer-last" type="text" placeholder="Last name" required>
                    <input class="writer-share" type="number" placeholder="Share %" min="0" max="100" required>
                    <button type="button" class="remove-row-btn">Delete</button>
                `;
                wrapper.querySelector('.remove-row-btn').addEventListener('click', () => {
                    wrapper.remove();
                    if (writersContainer.querySelectorAll('.multi-input-row').length === 0) {
                        writersContainer.appendChild(createWriterRow());
                    }
                });
                return wrapper;
            }

            addWriterBtn.addEventListener('click', function () {
                writersContainer.appendChild(createWriterRow());
            });

            registrationForm.addEventListener('submit', async function (event) {
                event.preventDefault();

                const getArtistValue = () => {
                    const input = artistsContainer.querySelector('.artist-input');
                    return input ? input.value.trim() : '';
                };

                const getWriterValues = () => {
                    return Array.from(writersContainer.querySelectorAll('.multi-input-row')).map(row => {
                        const first = row.querySelector('.writer-first').value.trim();
                        const middle = row.querySelector('.writer-middle').value.trim();
                        const last = row.querySelector('.writer-last').value.trim();
                        const share = row.querySelector('.writer-share').value.trim();
                        return { first, middle, last, share: share ? Number(share) : 0 };
                    }).filter(item => item.first.length > 0 && item.last.length > 0);
                };

                const artistName = getArtistValue();
                const writerNames = getWriterValues();
                const totalWriterShare = writerNames.reduce((sum, writer) => sum + writer.share, 0);

                const songFileInput = document.getElementById('songFile');
                const songFile = songFileInput && songFileInput.files.length > 0 ? songFileInput.files[0] : null;

                if (!registrationForm.songTitle.value.trim() || !registrationForm.caeIpi.value.trim() || !registrationForm.isrc.value.trim() || !artistName || writerNames.length === 0 || !songFile) {
                    registrationStatus.textContent = 'Please fill in the required fields: song title, artist name, at least one songwriter, CAE/IPI, ISRC, and upload a song file.';
                    registrationStatus.className = 'registration-status error';
                    return;
                }

                if (totalWriterShare !== 100) {
                    registrationStatus.textContent = 'Writer split shares must total 100%.';
                    registrationStatus.className = 'registration-status error';
                    return;
                }

                const formData = new FormData();
                formData.append('songTitle', registrationForm.songTitle.value.trim());
                formData.append('artistName', artistName);
                formData.append('writerNames', JSON.stringify(writerNames));
                formData.append('collectionSociety', registrationForm.collectionSociety.value);
                formData.append('caeIpi', registrationForm.caeIpi.value.trim());
                formData.append('isrc', registrationForm.isrc.value.trim());
                formData.append('publisher', registrationForm.publisher.value.trim());
                formData.append('songFile', songFile);

                registrationStatus.textContent = 'Registering...';
                try {
                    const response = await fetch('/song/register', {
                        method: 'POST',
                        body: formData
                    });

                    const result = await response.json();

                    if (!response.ok) {
                        registrationStatus.textContent = result.message || 'Registration failed.';
                        registrationStatus.className = 'registration-status error';
                        return;
                    }

                    let statusMsg = result.message || 'Song registered successfully.';
                    if (result.song && result.song.ipfs_cid) {
                        statusMsg += `\nIPFS CID: <a href="https://ipfs.io/ipfs/${result.song.ipfs_cid}" target="_blank">${result.song.ipfs_cid}</a>`;
                    }
                    registrationStatus.innerHTML = statusMsg;
                    registrationStatus.className = 'registration-status success';
                    registrationForm.reset();
                    artistsContainer.innerHTML = '';
                    writersContainer.innerHTML = '';
                    artistsContainer.appendChild(createInputRow('artist-input', 'Artist name'));
                    writersContainer.appendChild(createWriterRow());
                    // Reload library to show new song
                    if (typeof loadLibrary === 'function') {
                        loadLibrary();
                    }
                } catch (error) {
                    registrationStatus.textContent = 'Unable to register song. Please try again later.';
                    registrationStatus.className = 'registration-status error';
                    console.error('Song registration error:', error);
                }
            });
        </script>
    </body>
</html>





{
  "dependencies": {
    "@openzeppelin/contracts": "^5.6.1",
    "ethers": "^6.16.0"
  },
  "name": "independent-work-2026",
  "version": "1.0.0",
  "main": "wallet.js",
  "devDependencies": {
    "@nomicfoundation/hardhat-toolbox": "^7.0.0",
    "hardhat": "^3.3.0"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": ""
}






{
  "name": "independent-work-2026",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "independent-work-2026",
      "version": "1.0.0",
      "license": "ISC",
      "dependencies": {
        "@openzeppelin/contracts": "^5.6.1",
        "ethers": "^6.16.0"
      },
      "devDependencies": {
        "@nomicfoundation/hardhat-toolbox": "hh2",
        "hardhat": "^2.22.0"
      }
    },
    "node_modules/@adraffy/ens-normalize": {
      "version": "1.10.1",
      "resolved": "https://registry.npmjs.org/@adraffy/ens-normalize/-/ens-normalize-1.10.1.tgz",
      "integrity": "sha512-96Z2IP3mYmF1Xg2cDm8f1gWGf/HUVedQ3FMifV4kG/PQ4yEP51xDtRAEfhVNt5f/uzpNkZHwWQuUcu6D6K+Ekw==",
      "license": "MIT"
    },
    "node_modules/@ethereumjs/rlp": {
      "version": "5.0.2",
      "resolved": "https://registry.npmjs.org/@ethereumjs/rlp/-/rlp-5.0.2.tgz",
      "integrity": "sha512-DziebCdg4JpGlEqEdGgXmjqcFoJi+JGulUXwEjsZGAscAQ7MyD/7LE/GVCP29vEQxKc7AAwjT3A2ywHp2xfoCA==",
      "dev": true,
      "license": "MPL-2.0",
      "bin": {
        "rlp": "bin/rlp.cjs"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@ethereumjs/util": {
      "version": "9.1.0",
      "resolved": "https://registry.npmjs.org/@ethereumjs/util/-/util-9.1.0.tgz",
      "integrity": "sha512-XBEKsYqLGXLah9PNJbgdkigthkG7TAGvlD/sH12beMXEyHDyigfcbdvHhmLyDWgDyOJn4QwiQUaF7yeuhnjdog==",
      "dev": true,
      "license": "MPL-2.0",
      "dependencies": {
        "@ethereumjs/rlp": "^5.0.2",
        "ethereum-cryptography": "^2.2.1"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@ethereumjs/util/node_modules/@noble/curves": {
      "version": "1.4.2",
      "resolved": "https://registry.npmjs.org/@noble/curves/-/curves-1.4.2.tgz",
      "integrity": "sha512-TavHr8qycMChk8UwMld0ZDRvatedkzWfH8IiaeGCfymOP5i0hSCozz9vHOL0nkwk7HRMlFnAiKpS2jrUmSybcw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@noble/hashes": "1.4.0"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/@ethereumjs/util/node_modules/@noble/hashes": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/@noble/hashes/-/hashes-1.4.0.tgz",
      "integrity": "sha512-V1JJ1WTRUqHHrOSh597hURcMqVKVGL/ea3kv0gSnEdsEZ0/+VyPghM1lMNGc00z7CIQorSvbKpuJkxvuHbvdbg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 16"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/@ethereumjs/util/node_modules/@scure/bip32": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/@scure/bip32/-/bip32-1.4.0.tgz",
      "integrity": "sha512-sVUpc0Vq3tXCkDGYVWGIZTRfnvu8LoTDaev7vbwh0omSvVORONr960MQWdKqJDCReIEmTj3PAr73O3aoxz7OPg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@noble/curves": "~1.4.0",
        "@noble/hashes": "~1.4.0",
        "@scure/base": "~1.1.6"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/@ethereumjs/util/node_modules/@scure/bip39": {
      "version": "1.3.0",
      "resolved": "https://registry.npmjs.org/@scure/bip39/-/bip39-1.3.0.tgz",
      "integrity": "sha512-disdg7gHuTDZtY+ZdkmLpPCk7fxZSu3gBiEGuoC1XYxv9cGx3Z6cpTggCgW6odSOOIXCiDjuGejW+aJKCY/pIQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@noble/hashes": "~1.4.0",
        "@scure/base": "~1.1.6"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/@ethereumjs/util/node_modules/ethereum-cryptography": {
      "version": "2.2.1",
      "resolved": "https://registry.npmjs.org/ethereum-cryptography/-/ethereum-cryptography-2.2.1.tgz",
      "integrity": "sha512-r/W8lkHSiTLxUxW8Rf3u4HGB0xQweG2RyETjywylKZSzLWoWAijRz8WCuOtJ6wah+avllXBqZuk29HCCvhEIRg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@noble/curves": "1.4.2",
        "@noble/hashes": "1.4.0",
        "@scure/bip32": "1.4.0",
        "@scure/bip39": "1.3.0"
      }
    },
    "node_modules/@ethersproject/abi": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/abi/-/abi-5.8.0.tgz",
      "integrity": "sha512-b9YS/43ObplgyV6SlyQsG53/vkSal0MNA1fskSC4mbnCMi8R+NkcH8K9FPYNESf6jUefBUniE4SOKms0E/KK1Q==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/address": "^5.8.0",
        "@ethersproject/bignumber": "^5.8.0",
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/constants": "^5.8.0",
        "@ethersproject/hash": "^5.8.0",
        "@ethersproject/keccak256": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/properties": "^5.8.0",
        "@ethersproject/strings": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/abstract-provider": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/abstract-provider/-/abstract-provider-5.8.0.tgz",
      "integrity": "sha512-wC9SFcmh4UK0oKuLJQItoQdzS/qZ51EJegK6EmAWlh+OptpQ/npECOR3QqECd8iGHC0RJb4WKbVdSfif4ammrg==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bignumber": "^5.8.0",
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/networks": "^5.8.0",
        "@ethersproject/properties": "^5.8.0",
        "@ethersproject/transactions": "^5.8.0",
        "@ethersproject/web": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/abstract-signer": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/abstract-signer/-/abstract-signer-5.8.0.tgz",
      "integrity": "sha512-N0XhZTswXcmIZQdYtUnd79VJzvEwXQw6PK0dTl9VoYrEBxxCPXqS0Eod7q5TNKRxe1/5WUMuR0u0nqTF/avdCA==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/abstract-provider": "^5.8.0",
        "@ethersproject/bignumber": "^5.8.0",
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/properties": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/address": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/address/-/address-5.8.0.tgz",
      "integrity": "sha512-GhH/abcC46LJwshoN+uBNoKVFPxUuZm6dA257z0vZkKmU1+t8xTn8oK7B9qrj8W2rFRMch4gbJl6PmVxjxBEBA==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bignumber": "^5.8.0",
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/keccak256": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/rlp": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/base64": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/base64/-/base64-5.8.0.tgz",
      "integrity": "sha512-lN0oIwfkYj9LbPx4xEkie6rAMJtySbpOAFXSDVQaBnAzYfB4X2Qr+FXJGxMoc3Bxp2Sm8OwvzMrywxyw0gLjIQ==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bytes": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/bignumber": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/bignumber/-/bignumber-5.8.0.tgz",
      "integrity": "sha512-ZyaT24bHaSeJon2tGPKIiHszWjD/54Sz8t57Toch475lCLljC6MgPmxk7Gtzz+ddNN5LuHea9qhAe0x3D+uYPA==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "bn.js": "^5.2.1"
      }
    },
    "node_modules/@ethersproject/bytes": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/bytes/-/bytes-5.8.0.tgz",
      "integrity": "sha512-vTkeohgJVCPVHu5c25XWaWQOZ4v+DkGoC42/TS2ond+PARCxTJvgTFUNDZovyQ/uAQ4EcpqqowKydcdmRKjg7A==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/logger": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/constants": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/constants/-/constants-5.8.0.tgz",
      "integrity": "sha512-wigX4lrf5Vu+axVTIvNsuL6YrV4O5AXl5ubcURKMEME5TnWBouUh0CDTWxZ2GpnRn1kcCgE7l8O5+VbV9QTTcg==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bignumber": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/hash": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/hash/-/hash-5.8.0.tgz",
      "integrity": "sha512-ac/lBcTbEWW/VGJij0CNSw/wPcw9bSRgCB0AIBz8CvED/jfvDoV9hsIIiWfvWmFEi8RcXtlNwp2jv6ozWOsooA==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/abstract-signer": "^5.8.0",
        "@ethersproject/address": "^5.8.0",
        "@ethersproject/base64": "^5.8.0",
        "@ethersproject/bignumber": "^5.8.0",
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/keccak256": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/properties": "^5.8.0",
        "@ethersproject/strings": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/keccak256": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/keccak256/-/keccak256-5.8.0.tgz",
      "integrity": "sha512-A1pkKLZSz8pDaQ1ftutZoaN46I6+jvuqugx5KYNeQOPqq+JZ0Txm7dlWesCHB5cndJSu5vP2VKptKf7cksERng==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bytes": "^5.8.0",
        "js-sha3": "0.8.0"
      }
    },
    "node_modules/@ethersproject/logger": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/logger/-/logger-5.8.0.tgz",
      "integrity": "sha512-Qe6knGmY+zPPWTC+wQrpitodgBfH7XoceCGL5bJVejmH+yCS3R8jJm8iiWuvWbG76RUmyEG53oqv6GMVWqunjA==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT"
    },
    "node_modules/@ethersproject/networks": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/networks/-/networks-5.8.0.tgz",
      "integrity": "sha512-egPJh3aPVAzbHwq8DD7Po53J4OUSsA1MjQp8Vf/OZPav5rlmWUaFLiq8cvQiGK0Z5K6LYzm29+VA/p4RL1FzNg==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/logger": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/properties": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/properties/-/properties-5.8.0.tgz",
      "integrity": "sha512-PYuiEoQ+FMaZZNGrStmN7+lWjlsoufGIHdww7454FIaGdbe/p5rnaCXTr5MtBYl3NkeoVhHZuyzChPeGeKIpQw==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/logger": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/rlp": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/rlp/-/rlp-5.8.0.tgz",
      "integrity": "sha512-LqZgAznqDbiEunaUvykH2JAoXTT9NV0Atqk8rQN9nx9SEgThA/WMx5DnW8a9FOufo//6FZOCHZ+XiClzgbqV9Q==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/logger": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/signing-key": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/signing-key/-/signing-key-5.8.0.tgz",
      "integrity": "sha512-LrPW2ZxoigFi6U6aVkFN/fa9Yx/+4AtIUe4/HACTvKJdhm0eeb107EVCIQcrLZkxaSIgc/eCrX8Q1GtbH+9n3w==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/properties": "^5.8.0",
        "bn.js": "^5.2.1",
        "elliptic": "6.6.1",
        "hash.js": "1.1.7"
      }
    },
    "node_modules/@ethersproject/strings": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/strings/-/strings-5.8.0.tgz",
      "integrity": "sha512-qWEAk0MAvl0LszjdfnZ2uC8xbR2wdv4cDabyHiBh3Cldq/T8dPH3V4BbBsAYJUeonwD+8afVXld274Ls+Y1xXg==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/constants": "^5.8.0",
        "@ethersproject/logger": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/transactions": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/transactions/-/transactions-5.8.0.tgz",
      "integrity": "sha512-UglxSDjByHG0TuU17bDfCemZ3AnKO2vYrL5/2n2oXvKzvb7Cz+W9gOWXKARjp2URVwcWlQlPOEQyAviKwT4AHg==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/address": "^5.8.0",
        "@ethersproject/bignumber": "^5.8.0",
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/constants": "^5.8.0",
        "@ethersproject/keccak256": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/properties": "^5.8.0",
        "@ethersproject/rlp": "^5.8.0",
        "@ethersproject/signing-key": "^5.8.0"
      }
    },
    "node_modules/@ethersproject/web": {
      "version": "5.8.0",
      "resolved": "https://registry.npmjs.org/@ethersproject/web/-/web-5.8.0.tgz",
      "integrity": "sha512-j7+Ksi/9KfGviws6Qtf9Q7KCqRhpwrYKQPs+JBA/rKVFF/yaWLHJEH3zfVP2plVu+eys0d2DlFmhoQJayFewcw==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://gitcoin.co/grants/13/ethersjs-complete-simple-and-tiny-2"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@ethersproject/base64": "^5.8.0",
        "@ethersproject/bytes": "^5.8.0",
        "@ethersproject/logger": "^5.8.0",
        "@ethersproject/properties": "^5.8.0",
        "@ethersproject/strings": "^5.8.0"
      }
    },
    "node_modules/@fastify/busboy": {
      "version": "2.1.1",
      "resolved": "https://registry.npmjs.org/@fastify/busboy/-/busboy-2.1.1.tgz",
      "integrity": "sha512-vBZP4NlzfOlerQTnba4aqZoMhE/a9HY7HRqoOPaETQcSQuWEIyZMHGfVu6w9wGtGK5fED5qRs2DteVCjOH60sA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=14"
      }
    },
    "node_modules/@noble/curves": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@noble/curves/-/curves-1.2.0.tgz",
      "integrity": "sha512-oYclrNgRaM9SsBUBVbb8M6DTV7ZHRTKugureoYEncY5c65HOmRzvSiTE3y5CYaPYJA/GVkrhXEoF0M3Ya9PMnw==",
      "license": "MIT",
      "dependencies": {
        "@noble/hashes": "1.3.2"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/@noble/hashes": {
      "version": "1.3.2",
      "resolved": "https://registry.npmjs.org/@noble/hashes/-/hashes-1.3.2.tgz",
      "integrity": "sha512-MVC8EAQp7MvEcm30KWENFjgR+Mkmf+D189XJTkFIlwohU5hcBbn1ZkKq7KVTi2Hme3PMGF390DaL52beVrIihQ==",
      "license": "MIT",
      "engines": {
        "node": ">= 16"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/@noble/secp256k1": {
      "version": "1.7.1",
      "resolved": "https://registry.npmjs.org/@noble/secp256k1/-/secp256k1-1.7.1.tgz",
      "integrity": "sha512-hOUk6AyBFmqVrv7k5WAw/LpszxVbj9gGN4JRkIX52fdFAj1UA61KXmZDvqVEm+pOyec3+fIeZB02LYa/pWOArw==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://paulmillr.com/funding/"
        }
      ],
      "license": "MIT"
    },
    "node_modules/@nomicfoundation/edr": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr/-/edr-0.12.0-next.23.tgz",
      "integrity": "sha512-F2/6HZh8Q9RsgkOIkRrckldbhPjIZY7d4mT9LYuW68miwGQ5l7CkAgcz9fRRiurA0+YJhtsbx/EyrD9DmX9BOw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@nomicfoundation/edr-darwin-arm64": "0.12.0-next.23",
        "@nomicfoundation/edr-darwin-x64": "0.12.0-next.23",
        "@nomicfoundation/edr-linux-arm64-gnu": "0.12.0-next.23",
        "@nomicfoundation/edr-linux-arm64-musl": "0.12.0-next.23",
        "@nomicfoundation/edr-linux-x64-gnu": "0.12.0-next.23",
        "@nomicfoundation/edr-linux-x64-musl": "0.12.0-next.23",
        "@nomicfoundation/edr-win32-x64-msvc": "0.12.0-next.23"
      },
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/edr-darwin-arm64": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr-darwin-arm64/-/edr-darwin-arm64-0.12.0-next.23.tgz",
      "integrity": "sha512-Amh7mRoDzZyJJ4efqoePqdoZOzharmSOttZuJDlVE5yy07BoE8hL6ZRpa5fNYn0LCqn/KoWs8OHANWxhKDGhvQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/edr-darwin-x64": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr-darwin-x64/-/edr-darwin-x64-0.12.0-next.23.tgz",
      "integrity": "sha512-9wn489FIQm7m0UCD+HhktjWx6vskZzeZD9oDc2k9ZvbBzdXwPp5tiDqUBJ+eQpByAzCDfteAJwRn2lQCE0U+Iw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/edr-linux-arm64-gnu": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr-linux-arm64-gnu/-/edr-linux-arm64-gnu-0.12.0-next.23.tgz",
      "integrity": "sha512-nlk5EejSzEUfEngv0Jkhqq3/wINIfF2ED9wAofc22w/V1DV99ASh9l3/e/MIHOQFecIZ9MDqt0Em9/oDyB1Uew==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/edr-linux-arm64-musl": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr-linux-arm64-musl/-/edr-linux-arm64-musl-0.12.0-next.23.tgz",
      "integrity": "sha512-SJuPBp3Rc6vM92UtVTUxZQ/QlLhLfwTftt2XUiYohmGKB3RjGzpgduEFMCA0LEnucUckU6UHrJNFHiDm77C4PQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/edr-linux-x64-gnu": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr-linux-x64-gnu/-/edr-linux-x64-gnu-0.12.0-next.23.tgz",
      "integrity": "sha512-NU+Qs3u7Qt6t3bJFdmmjd5CsvgI2bPPzO31KifM2Ez96/jsXYho5debtTQnimlb5NAqiHTSlxjh/F8ROcptmeQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/edr-linux-x64-musl": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr-linux-x64-musl/-/edr-linux-x64-musl-0.12.0-next.23.tgz",
      "integrity": "sha512-F78fZA2h6/ssiCSZOovlgIu0dUeI7ItKPsDDF3UUlIibef052GCXmliMinC90jVPbrjUADMd1BUwjfI0Z8OllQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/edr-win32-x64-msvc": {
      "version": "0.12.0-next.23",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/edr-win32-x64-msvc/-/edr-win32-x64-msvc-0.12.0-next.23.tgz",
      "integrity": "sha512-IfJZQJn7d/YyqhmguBIGoCKjE9dKjbu6V6iNEPApfwf5JyyjHYyyfkLU4rf7hygj57bfH4sl1jtQ6r8HnT62lw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 20"
      }
    },
    "node_modules/@nomicfoundation/hardhat-toolbox": {
      "version": "7.0.0",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/hardhat-toolbox/-/hardhat-toolbox-7.0.0.tgz",
      "integrity": "sha512-pMoxUU0WWxXv5zkE6mm3JZcvLN94TCax+NVZv5TMscnfwQ42lm+qEAnNxuGNneFbo8JGbHu1B6aEzV08bhmI3w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@nomicfoundation/solidity-analyzer": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer/-/solidity-analyzer-0.1.2.tgz",
      "integrity": "sha512-q4n32/FNKIhQ3zQGGw5CvPF6GTvDCpYwIf7bEY/dZTZbgfDsHyjJwURxUJf3VQuuJj+fDIFl4+KkBVbw4Ef6jA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 12"
      },
      "optionalDependencies": {
        "@nomicfoundation/solidity-analyzer-darwin-arm64": "0.1.2",
        "@nomicfoundation/solidity-analyzer-darwin-x64": "0.1.2",
        "@nomicfoundation/solidity-analyzer-linux-arm64-gnu": "0.1.2",
        "@nomicfoundation/solidity-analyzer-linux-arm64-musl": "0.1.2",
        "@nomicfoundation/solidity-analyzer-linux-x64-gnu": "0.1.2",
        "@nomicfoundation/solidity-analyzer-linux-x64-musl": "0.1.2",
        "@nomicfoundation/solidity-analyzer-win32-x64-msvc": "0.1.2"
      }
    },
    "node_modules/@nomicfoundation/solidity-analyzer-darwin-arm64": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer-darwin-arm64/-/solidity-analyzer-darwin-arm64-0.1.2.tgz",
      "integrity": "sha512-JaqcWPDZENCvm++lFFGjrDd8mxtf+CtLd2MiXvMNTBD33dContTZ9TWETwNFwg7JTJT5Q9HEecH7FA+HTSsIUw==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/@nomicfoundation/solidity-analyzer-darwin-x64": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer-darwin-x64/-/solidity-analyzer-darwin-x64-0.1.2.tgz",
      "integrity": "sha512-fZNmVztrSXC03e9RONBT+CiksSeYcxI1wlzqyr0L7hsQlK1fzV+f04g2JtQ1c/Fe74ZwdV6aQBdd6Uwl1052sw==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/@nomicfoundation/solidity-analyzer-linux-arm64-gnu": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer-linux-arm64-gnu/-/solidity-analyzer-linux-arm64-gnu-0.1.2.tgz",
      "integrity": "sha512-3d54oc+9ZVBuB6nbp8wHylk4xh0N0Gc+bk+/uJae+rUgbOBwQSfuGIbAZt1wBXs5REkSmynEGcqx6DutoK0tPA==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/@nomicfoundation/solidity-analyzer-linux-arm64-musl": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer-linux-arm64-musl/-/solidity-analyzer-linux-arm64-musl-0.1.2.tgz",
      "integrity": "sha512-iDJfR2qf55vgsg7BtJa7iPiFAsYf2d0Tv/0B+vhtnI16+wfQeTbP7teookbGvAo0eJo7aLLm0xfS/GTkvHIucA==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/@nomicfoundation/solidity-analyzer-linux-x64-gnu": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer-linux-x64-gnu/-/solidity-analyzer-linux-x64-gnu-0.1.2.tgz",
      "integrity": "sha512-9dlHMAt5/2cpWyuJ9fQNOUXFB/vgSFORg1jpjX1Mh9hJ/MfZXlDdHQ+DpFCs32Zk5pxRBb07yGvSHk9/fezL+g==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/@nomicfoundation/solidity-analyzer-linux-x64-musl": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer-linux-x64-musl/-/solidity-analyzer-linux-x64-musl-0.1.2.tgz",
      "integrity": "sha512-GzzVeeJob3lfrSlDKQw2bRJ8rBf6mEYaWY+gW0JnTDHINA0s2gPR4km5RLIj1xeZZOYz4zRw+AEeYgLRqB2NXg==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/@nomicfoundation/solidity-analyzer-win32-x64-msvc": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/@nomicfoundation/solidity-analyzer-win32-x64-msvc/-/solidity-analyzer-win32-x64-msvc-0.1.2.tgz",
      "integrity": "sha512-Fdjli4DCcFHb4Zgsz0uEJXZ2K7VEO+w5KVv7HmT7WO10iODdU9csC2az4jrhEsRtiR9Gfd74FlG0NYlw1BMdyA==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/@openzeppelin/contracts": {
      "version": "5.6.1",
      "resolved": "https://registry.npmjs.org/@openzeppelin/contracts/-/contracts-5.6.1.tgz",
      "integrity": "sha512-Ly6SlsVJ3mj+b18W3R8gNufB7dTICT105fJhodGAGgyC2oqnBAhqSiNDJ8V8DLY05cCz81GLI0CU5vNYA1EC/w==",
      "license": "MIT"
    },
    "node_modules/@scure/base": {
      "version": "1.1.9",
      "resolved": "https://registry.npmjs.org/@scure/base/-/base-1.1.9.tgz",
      "integrity": "sha512-8YKhl8GHiNI/pU2VMaofa2Tor7PJRAjwQLBBuilkJ9L5+13yVbC7JO/wS7piioAvPSwR3JKM1IJ/u4xQzbcXKg==",
      "dev": true,
      "license": "MIT",
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/@scure/bip32": {
      "version": "1.1.5",
      "resolved": "https://registry.npmjs.org/@scure/bip32/-/bip32-1.1.5.tgz",
      "integrity": "sha512-XyNh1rB0SkEqd3tXcXMi+Xe1fvg+kUIcoRIEujP1Jgv7DqW2r9lg3Ah0NkFaCs9sTkQAQA8kw7xiRXzENi9Rtw==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://paulmillr.com/funding/"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@noble/hashes": "~1.2.0",
        "@noble/secp256k1": "~1.7.0",
        "@scure/base": "~1.1.0"
      }
    },
    "node_modules/@scure/bip32/node_modules/@noble/hashes": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@noble/hashes/-/hashes-1.2.0.tgz",
      "integrity": "sha512-FZfhjEDbT5GRswV3C6uvLPHMiVD6lQBmpoX5+eSiPaMTXte/IKqI5dykDxzZB/WBeK/CDuQRBWarPdi3FNY2zQ==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://paulmillr.com/funding/"
        }
      ],
      "license": "MIT"
    },
    "node_modules/@scure/bip39": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/@scure/bip39/-/bip39-1.1.1.tgz",
      "integrity": "sha512-t+wDck2rVkh65Hmv280fYdVdY25J9YeEUIgn2LG1WM6gxFkGzcksoDiUkWVpVp3Oex9xGC68JU2dSbUfwZ2jPg==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://paulmillr.com/funding/"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@noble/hashes": "~1.2.0",
        "@scure/base": "~1.1.0"
      }
    },
    "node_modules/@scure/bip39/node_modules/@noble/hashes": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@noble/hashes/-/hashes-1.2.0.tgz",
      "integrity": "sha512-FZfhjEDbT5GRswV3C6uvLPHMiVD6lQBmpoX5+eSiPaMTXte/IKqI5dykDxzZB/WBeK/CDuQRBWarPdi3FNY2zQ==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://paulmillr.com/funding/"
        }
      ],
      "license": "MIT"
    },
    "node_modules/@sentry/core": {
      "version": "5.30.0",
      "resolved": "https://registry.npmjs.org/@sentry/core/-/core-5.30.0.tgz",
      "integrity": "sha512-TmfrII8w1PQZSZgPpUESqjB+jC6MvZJZdLtE/0hZ+SrnKhW3x5WlYLvTXZpcWePYBku7rl2wn1RZu6uT0qCTeg==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "@sentry/hub": "5.30.0",
        "@sentry/minimal": "5.30.0",
        "@sentry/types": "5.30.0",
        "@sentry/utils": "5.30.0",
        "tslib": "^1.9.3"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/@sentry/core/node_modules/tslib": {
      "version": "1.14.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-1.14.1.tgz",
      "integrity": "sha512-Xni35NKzjgMrwevysHTCArtLDpPvye8zV/0E4EyYn43P7/7qvQwPh9BGkHewbMulVntbigmcT7rdX3BNo9wRJg==",
      "dev": true,
      "license": "0BSD"
    },
    "node_modules/@sentry/hub": {
      "version": "5.30.0",
      "resolved": "https://registry.npmjs.org/@sentry/hub/-/hub-5.30.0.tgz",
      "integrity": "sha512-2tYrGnzb1gKz2EkMDQcfLrDTvmGcQPuWxLnJKXJvYTQDGLlEvi2tWz1VIHjunmOvJrB5aIQLhm+dcMRwFZDCqQ==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "@sentry/types": "5.30.0",
        "@sentry/utils": "5.30.0",
        "tslib": "^1.9.3"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/@sentry/hub/node_modules/tslib": {
      "version": "1.14.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-1.14.1.tgz",
      "integrity": "sha512-Xni35NKzjgMrwevysHTCArtLDpPvye8zV/0E4EyYn43P7/7qvQwPh9BGkHewbMulVntbigmcT7rdX3BNo9wRJg==",
      "dev": true,
      "license": "0BSD"
    },
    "node_modules/@sentry/minimal": {
      "version": "5.30.0",
      "resolved": "https://registry.npmjs.org/@sentry/minimal/-/minimal-5.30.0.tgz",
      "integrity": "sha512-BwWb/owZKtkDX+Sc4zCSTNcvZUq7YcH3uAVlmh/gtR9rmUvbzAA3ewLuB3myi4wWRAMEtny6+J/FN/x+2wn9Xw==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "@sentry/hub": "5.30.0",
        "@sentry/types": "5.30.0",
        "tslib": "^1.9.3"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/@sentry/minimal/node_modules/tslib": {
      "version": "1.14.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-1.14.1.tgz",
      "integrity": "sha512-Xni35NKzjgMrwevysHTCArtLDpPvye8zV/0E4EyYn43P7/7qvQwPh9BGkHewbMulVntbigmcT7rdX3BNo9wRJg==",
      "dev": true,
      "license": "0BSD"
    },
    "node_modules/@sentry/node": {
      "version": "5.30.0",
      "resolved": "https://registry.npmjs.org/@sentry/node/-/node-5.30.0.tgz",
      "integrity": "sha512-Br5oyVBF0fZo6ZS9bxbJZG4ApAjRqAnqFFurMVJJdunNb80brh7a5Qva2kjhm+U6r9NJAB5OmDyPkA1Qnt+QVg==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "@sentry/core": "5.30.0",
        "@sentry/hub": "5.30.0",
        "@sentry/tracing": "5.30.0",
        "@sentry/types": "5.30.0",
        "@sentry/utils": "5.30.0",
        "cookie": "^0.4.1",
        "https-proxy-agent": "^5.0.0",
        "lru_map": "^0.3.3",
        "tslib": "^1.9.3"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/@sentry/node/node_modules/tslib": {
      "version": "1.14.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-1.14.1.tgz",
      "integrity": "sha512-Xni35NKzjgMrwevysHTCArtLDpPvye8zV/0E4EyYn43P7/7qvQwPh9BGkHewbMulVntbigmcT7rdX3BNo9wRJg==",
      "dev": true,
      "license": "0BSD"
    },
    "node_modules/@sentry/tracing": {
      "version": "5.30.0",
      "resolved": "https://registry.npmjs.org/@sentry/tracing/-/tracing-5.30.0.tgz",
      "integrity": "sha512-dUFowCr0AIMwiLD7Fs314Mdzcug+gBVo/+NCMyDw8tFxJkwWAKl7Qa2OZxLQ0ZHjakcj1hNKfCQJ9rhyfOl4Aw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@sentry/hub": "5.30.0",
        "@sentry/minimal": "5.30.0",
        "@sentry/types": "5.30.0",
        "@sentry/utils": "5.30.0",
        "tslib": "^1.9.3"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/@sentry/tracing/node_modules/tslib": {
      "version": "1.14.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-1.14.1.tgz",
      "integrity": "sha512-Xni35NKzjgMrwevysHTCArtLDpPvye8zV/0E4EyYn43P7/7qvQwPh9BGkHewbMulVntbigmcT7rdX3BNo9wRJg==",
      "dev": true,
      "license": "0BSD"
    },
    "node_modules/@sentry/types": {
      "version": "5.30.0",
      "resolved": "https://registry.npmjs.org/@sentry/types/-/types-5.30.0.tgz",
      "integrity": "sha512-R8xOqlSTZ+htqrfteCWU5Nk0CDN5ApUTvrlvBuiH1DyP6czDZ4ktbZB0hAgBlVcK0U+qpD3ag3Tqqpa5Q67rPw==",
      "dev": true,
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/@sentry/utils": {
      "version": "5.30.0",
      "resolved": "https://registry.npmjs.org/@sentry/utils/-/utils-5.30.0.tgz",
      "integrity": "sha512-zaYmoH0NWWtvnJjC9/CBseXMtKHm/tm40sz3YfJRxeQjyzRqNQPgivpd9R/oDJCYj999mzdW382p/qi2ypjLww==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "@sentry/types": "5.30.0",
        "tslib": "^1.9.3"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/@sentry/utils/node_modules/tslib": {
      "version": "1.14.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-1.14.1.tgz",
      "integrity": "sha512-Xni35NKzjgMrwevysHTCArtLDpPvye8zV/0E4EyYn43P7/7qvQwPh9BGkHewbMulVntbigmcT7rdX3BNo9wRJg==",
      "dev": true,
      "license": "0BSD"
    },
    "node_modules/adm-zip": {
      "version": "0.4.16",
      "resolved": "https://registry.npmjs.org/adm-zip/-/adm-zip-0.4.16.tgz",
      "integrity": "sha512-TFi4HBKSGfIKsK5YCkKaaFG2m4PEDyViZmEwof3MTIgzimHLto6muaHVpbrljdIvIrFZzEq/p4nafOeLcYegrg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.3.0"
      }
    },
    "node_modules/aes-js": {
      "version": "4.0.0-beta.5",
      "resolved": "https://registry.npmjs.org/aes-js/-/aes-js-4.0.0-beta.5.tgz",
      "integrity": "sha512-G965FqalsNyrPqgEGON7nIx1e/OVENSgiEIzyC63haUMuvNnwIgIjMs52hlTCKhkBny7A2ORNlfY9Zu+jmGk1Q==",
      "license": "MIT"
    },
    "node_modules/agent-base": {
      "version": "6.0.2",
      "resolved": "https://registry.npmjs.org/agent-base/-/agent-base-6.0.2.tgz",
      "integrity": "sha512-RZNwNclF7+MS/8bDg70amg32dyeZGZxiDuQmZxKLAlQjr3jGyLx+4Kkk58UO7D2QdgFIQCovuSuZESne6RG6XQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "debug": "4"
      },
      "engines": {
        "node": ">= 6.0.0"
      }
    },
    "node_modules/aggregate-error": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/aggregate-error/-/aggregate-error-3.1.0.tgz",
      "integrity": "sha512-4I7Td01quW/RpocfNayFdFVk1qSuoh0E7JrbRJ16nH01HhKFQ88INq9Sd+nd72zqRySlr9BmDA8xlEJ6vJMrYA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "clean-stack": "^2.0.0",
        "indent-string": "^4.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/ansi-align": {
      "version": "3.0.1",
      "resolved": "https://registry.npmjs.org/ansi-align/-/ansi-align-3.0.1.tgz",
      "integrity": "sha512-IOfwwBF5iczOjp/WeY4YxyjqAFMQoZufdQWDd19SEExbVLNXqvpzSJ/M7Za4/sCPmQ0+GRquoA7bGcINcxew6w==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "string-width": "^4.1.0"
      }
    },
    "node_modules/ansi-colors": {
      "version": "4.1.3",
      "resolved": "https://registry.npmjs.org/ansi-colors/-/ansi-colors-4.1.3.tgz",
      "integrity": "sha512-/6w/C21Pm1A7aZitlI5Ni/2J6FFQN8i1Cvz3kHABAAbw93v/NlvKdVOqz7CCWz/3iv/JplRSEEZ83XION15ovw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/ansi-escapes": {
      "version": "4.3.2",
      "resolved": "https://registry.npmjs.org/ansi-escapes/-/ansi-escapes-4.3.2.tgz",
      "integrity": "sha512-gKXj5ALrKWQLsYG9jlTRmR/xKluxHV+Z9QEwNIgCfM1/uwPMCuzVVnh5mwTd+OuBZcwSIMbqssNWRm1lE51QaQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "type-fest": "^0.21.3"
      },
      "engines": {
        "node": ">=8"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/ansi-regex": {
      "version": "5.0.1",
      "resolved": "https://registry.npmjs.org/ansi-regex/-/ansi-regex-5.0.1.tgz",
      "integrity": "sha512-quJQXlTSUGL2LH9SUXo8VwsY4soanhgo6LNSm84E1LBcE8s3O0wpdiRzyR9z/ZZJMlMWv37qOOb9pdJlMUEKFQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/ansi-styles": {
      "version": "4.3.0",
      "resolved": "https://registry.npmjs.org/ansi-styles/-/ansi-styles-4.3.0.tgz",
      "integrity": "sha512-zbB9rCJAT1rbjiVDb2hqKFHNYLxgtk8NURxZ3IZwD3F6NtxbXZQCnnSi1Lkx+IDohdPlFp222wVALIheZJQSEg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "color-convert": "^2.0.1"
      },
      "engines": {
        "node": ">=8"
      },
      "funding": {
        "url": "https://github.com/chalk/ansi-styles?sponsor=1"
      }
    },
    "node_modules/anymatch": {
      "version": "3.1.3",
      "resolved": "https://registry.npmjs.org/anymatch/-/anymatch-3.1.3.tgz",
      "integrity": "sha512-KMReFUr0B4t+D+OBkjR3KYqvocp2XaSzO55UcB6mgQMd3KbcE+mWTyvVV7D/zsdEbNnV6acZUutkiHQXvTr1Rw==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "normalize-path": "^3.0.0",
        "picomatch": "^2.0.4"
      },
      "engines": {
        "node": ">= 8"
      }
    },
    "node_modules/anymatch/node_modules/picomatch": {
      "version": "2.3.2",
      "resolved": "https://registry.npmjs.org/picomatch/-/picomatch-2.3.2.tgz",
      "integrity": "sha512-V7+vQEJ06Z+c5tSye8S+nHUfI51xoXIXjHQ99cQtKUkQqqO1kO/KCJUfZXuB47h/YBlDhah2H3hdUGXn8ie0oA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8.6"
      },
      "funding": {
        "url": "https://github.com/sponsors/jonschlinkert"
      }
    },
    "node_modules/argparse": {
      "version": "2.0.1",
      "resolved": "https://registry.npmjs.org/argparse/-/argparse-2.0.1.tgz",
      "integrity": "sha512-8+9WqebbFzpX9OR+Wa6O29asIogeRMzcGtAINdpMHHyAg10f05aSFVBbcEqGf/PXw1EjAZ+q2/bEBg3DvurK3Q==",
      "dev": true,
      "license": "Python-2.0"
    },
    "node_modules/balanced-match": {
      "version": "1.0.2",
      "resolved": "https://registry.npmjs.org/balanced-match/-/balanced-match-1.0.2.tgz",
      "integrity": "sha512-3oSeUO0TMV67hN1AmbXsK4yaqU7tjiHlbxRDZOpH0KW9+CeX4bRAaX0Anxt0tx2MrpRpWwQaPwIlISEJhYU5Pw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/binary-extensions": {
      "version": "2.3.0",
      "resolved": "https://registry.npmjs.org/binary-extensions/-/binary-extensions-2.3.0.tgz",
      "integrity": "sha512-Ceh+7ox5qe7LJuLHoY0feh3pHuUDHAcRUeyL2VYghZwfpkNIy/+8Ocg0a3UuSoYzavmylwuLWQOf3hl0jjMMIw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/bn.js": {
      "version": "5.2.3",
      "resolved": "https://registry.npmjs.org/bn.js/-/bn.js-5.2.3.tgz",
      "integrity": "sha512-EAcmnPkxpntVL+DS7bO1zhcZNvCkxqtkd0ZY53h06GNQ3DEkkGZ/gKgmDv6DdZQGj9BgfSPKtJJ7Dp1GPP8f7w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/boxen": {
      "version": "5.1.2",
      "resolved": "https://registry.npmjs.org/boxen/-/boxen-5.1.2.tgz",
      "integrity": "sha512-9gYgQKXx+1nP8mP7CzFyaUARhg7D3n1dF/FnErWmu9l6JvGpNUN278h0aSb+QjoiKSWG+iZ3uHrcqk0qrY9RQQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ansi-align": "^3.0.0",
        "camelcase": "^6.2.0",
        "chalk": "^4.1.0",
        "cli-boxes": "^2.2.1",
        "string-width": "^4.2.2",
        "type-fest": "^0.20.2",
        "widest-line": "^3.1.0",
        "wrap-ansi": "^7.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/boxen/node_modules/type-fest": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/type-fest/-/type-fest-0.20.2.tgz",
      "integrity": "sha512-Ne+eE4r0/iWnpAxD852z3A+N0Bt5RN//NjJwRd2VFHEmrywxf5vsZlh4R6lixl6B+wz/8d+maTSAkN1FIkI3LQ==",
      "dev": true,
      "license": "(MIT OR CC0-1.0)",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/brace-expansion": {
      "version": "2.1.0",
      "resolved": "https://registry.npmjs.org/brace-expansion/-/brace-expansion-2.1.0.tgz",
      "integrity": "sha512-TN1kCZAgdgweJhWWpgKYrQaMNHcDULHkWwQIspdtjV4Y5aurRdZpjAqn6yX3FPqTA9ngHCc4hJxMAMgGfve85w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "balanced-match": "^1.0.0"
      }
    },
    "node_modules/braces": {
      "version": "3.0.3",
      "resolved": "https://registry.npmjs.org/braces/-/braces-3.0.3.tgz",
      "integrity": "sha512-yQbXgO/OSZVD2IsiLlro+7Hf6Q18EJrKSEsdoMzKePKXct3gvD8oLcOQdIzGupr5Fj+EDe8gO/lxc1BzfMpxvA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "fill-range": "^7.1.1"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/brorand": {
      "version": "1.1.0",
      "resolved": "https://registry.npmjs.org/brorand/-/brorand-1.1.0.tgz",
      "integrity": "sha512-cKV8tMCEpQs4hK/ik71d6LrPOnpkpGBR0wzxqr68g2m/LB2GxVYQroAjMJZRVM1Y4BCjCKc3vAamxSzOY2RP+w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/browser-stdout": {
      "version": "1.3.1",
      "resolved": "https://registry.npmjs.org/browser-stdout/-/browser-stdout-1.3.1.tgz",
      "integrity": "sha512-qhAVI1+Av2X7qelOfAIYwXONood6XlZE/fXaBSmW/T5SzLAmCgzi+eiWE7fUvbHaeNBQH13UftjpXxsfLkMpgw==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/buffer-from": {
      "version": "1.1.2",
      "resolved": "https://registry.npmjs.org/buffer-from/-/buffer-from-1.1.2.tgz",
      "integrity": "sha512-E+XQCRwSbaaiChtv6k6Dwgc+bx+Bs6vuKJHHl5kox/BaKbhiXzqQOwK4cO22yElGp2OCmjwVhT3HmxgyPGnJfQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/bytes": {
      "version": "3.1.2",
      "resolved": "https://registry.npmjs.org/bytes/-/bytes-3.1.2.tgz",
      "integrity": "sha512-/Nf7TyzTx6S3yRJObOAV7956r8cr2+Oj8AC5dt8wSP3BQAoeX58NoHyCU8P8zGkNXStjTSi6fzO6F0pBdcYbEg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 0.8"
      }
    },
    "node_modules/camelcase": {
      "version": "6.3.0",
      "resolved": "https://registry.npmjs.org/camelcase/-/camelcase-6.3.0.tgz",
      "integrity": "sha512-Gmy6FhYlCY7uOElZUSbxo2UCDH8owEk996gkbrpsgGtrJLM3J7jGxl9Ic7Qwwj4ivOE5AWZWRMecDdF7hqGjFA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/chalk": {
      "version": "4.1.2",
      "resolved": "https://registry.npmjs.org/chalk/-/chalk-4.1.2.tgz",
      "integrity": "sha512-oKnbhFyRIXpUuez8iBMmyEa4nbj4IOQyuhc/wy9kY7/WVPcwIO9VA668Pu8RkO7+0G76SLROeyw9CpQ061i4mA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ansi-styles": "^4.1.0",
        "supports-color": "^7.1.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/chalk/chalk?sponsor=1"
      }
    },
    "node_modules/chokidar": {
      "version": "4.0.3",
      "resolved": "https://registry.npmjs.org/chokidar/-/chokidar-4.0.3.tgz",
      "integrity": "sha512-Qgzu8kfBvo+cA4962jnP1KkS6Dop5NS6g7R5LFYJr4b8Ub94PPQXUksCw9PvXoeXPRRddRNC5C1JQUR2SMGtnA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "readdirp": "^4.0.1"
      },
      "engines": {
        "node": ">= 14.16.0"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/ci-info": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/ci-info/-/ci-info-2.0.0.tgz",
      "integrity": "sha512-5tK7EtrZ0N+OLFMthtqOj4fI2Jeb88C4CAZPu25LDVUgXJ0A3Js4PMGqrn0JU1W0Mh1/Z8wZzYPxqUrXeBboCQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/clean-stack": {
      "version": "2.2.0",
      "resolved": "https://registry.npmjs.org/clean-stack/-/clean-stack-2.2.0.tgz",
      "integrity": "sha512-4diC9HaTE+KRAMWhDhrGOECgWZxoevMc5TlkObMqNSsVU62PYzXZ/SMTjzyGAFF1YusgxGcSWTEXBhp0CPwQ1A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/cli-boxes": {
      "version": "2.2.1",
      "resolved": "https://registry.npmjs.org/cli-boxes/-/cli-boxes-2.2.1.tgz",
      "integrity": "sha512-y4coMcylgSCdVinjiDBuR8PCC2bLjyGTwEmPb9NHR/QaNU6EUOXcTY/s6VjGMD6ENSEaeQYHCY0GNGS5jfMwPw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/cliui": {
      "version": "7.0.4",
      "resolved": "https://registry.npmjs.org/cliui/-/cliui-7.0.4.tgz",
      "integrity": "sha512-OcRE68cOsVMXp1Yvonl/fzkQOyjLSu/8bhPDfQt0e0/Eb283TKP20Fs2MqoPsr9SwA595rRCA+QMzYc9nBP+JQ==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "string-width": "^4.2.0",
        "strip-ansi": "^6.0.0",
        "wrap-ansi": "^7.0.0"
      }
    },
    "node_modules/color-convert": {
      "version": "2.0.1",
      "resolved": "https://registry.npmjs.org/color-convert/-/color-convert-2.0.1.tgz",
      "integrity": "sha512-RRECPsj7iu/xb5oKYcsFHSppFNnsj/52OVTRKb4zP5onXwVF3zVmmToNcOfGC+CRDpfK/U584fMg38ZHCaElKQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "color-name": "~1.1.4"
      },
      "engines": {
        "node": ">=7.0.0"
      }
    },
    "node_modules/color-name": {
      "version": "1.1.4",
      "resolved": "https://registry.npmjs.org/color-name/-/color-name-1.1.4.tgz",
      "integrity": "sha512-dOy+3AuW3a2wNbZHIuMZpTcgjGuLU/uBL/ubcZF9OXbDo8ff4O8yVp5Bf0efS8uEoYo5q4Fx7dY9OgQGXgAsQA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/command-exists": {
      "version": "1.2.9",
      "resolved": "https://registry.npmjs.org/command-exists/-/command-exists-1.2.9.tgz",
      "integrity": "sha512-LTQ/SGc+s0Xc0Fu5WaKnR0YiygZkm9eKFvyS+fRsU7/ZWFF8ykFM6Pc9aCVf1+xasOOZpO3BAVgVrKvsqKHV7w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/commander": {
      "version": "8.3.0",
      "resolved": "https://registry.npmjs.org/commander/-/commander-8.3.0.tgz",
      "integrity": "sha512-OkTL9umf+He2DZkUq8f8J9of7yL6RJKI24dVITBmNfZBmri9zYZQrKkuXiKhyfPSu8tUhnVBB1iKXevvnlR4Ww==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 12"
      }
    },
    "node_modules/cookie": {
      "version": "0.4.2",
      "resolved": "https://registry.npmjs.org/cookie/-/cookie-0.4.2.tgz",
      "integrity": "sha512-aSWTXFzaKWkvHO1Ny/s+ePFpvKsPnjc551iI41v3ny/ow6tBG5Vd+FuqGNhh1LxOmVzOlGUriIlOaokOvhaStA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 0.6"
      }
    },
    "node_modules/debug": {
      "version": "4.4.3",
      "resolved": "https://registry.npmjs.org/debug/-/debug-4.4.3.tgz",
      "integrity": "sha512-RGwwWnwQvkVfavKVt22FGLw+xYSdzARwm0ru6DhTVA3umU5hZc28V3kO4stgYryrTlLpuvgI9GiijltAjNbcqA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ms": "^2.1.3"
      },
      "engines": {
        "node": ">=6.0"
      },
      "peerDependenciesMeta": {
        "supports-color": {
          "optional": true
        }
      }
    },
    "node_modules/decamelize": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/decamelize/-/decamelize-4.0.0.tgz",
      "integrity": "sha512-9iE1PgSik9HeIIw2JO94IidnE3eBoQrFJ3w7sFuzSX4DpmZ3v5sZpUiV5Swcf6mQEF+Y0ru8Neo+p+nyh2J+hQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/depd": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/depd/-/depd-2.0.0.tgz",
      "integrity": "sha512-g7nH6P6dyDioJogAAGprGpCtVImJhpPk/roCzdb3fIh61/s/nPsfR6onyMwkCAR/OlC3yBC0lESvUoQEAssIrw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 0.8"
      }
    },
    "node_modules/diff": {
      "version": "5.2.2",
      "resolved": "https://registry.npmjs.org/diff/-/diff-5.2.2.tgz",
      "integrity": "sha512-vtcDfH3TOjP8UekytvnHH1o1P4FcUdt4eQ1Y+Abap1tk/OB2MWQvcwS2ClCd1zuIhc3JKOx6p3kod8Vfys3E+A==",
      "dev": true,
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=0.3.1"
      }
    },
    "node_modules/elliptic": {
      "version": "6.6.1",
      "resolved": "https://registry.npmjs.org/elliptic/-/elliptic-6.6.1.tgz",
      "integrity": "sha512-RaddvvMatK2LJHqFJ+YA4WysVN5Ita9E35botqIYspQ4TkRAlCicdzKOjlyv/1Za5RyTNn7di//eEV0uTAfe3g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "bn.js": "^4.11.9",
        "brorand": "^1.1.0",
        "hash.js": "^1.0.0",
        "hmac-drbg": "^1.0.1",
        "inherits": "^2.0.4",
        "minimalistic-assert": "^1.0.1",
        "minimalistic-crypto-utils": "^1.0.1"
      }
    },
    "node_modules/elliptic/node_modules/bn.js": {
      "version": "4.12.3",
      "resolved": "https://registry.npmjs.org/bn.js/-/bn.js-4.12.3.tgz",
      "integrity": "sha512-fGTi3gxV/23FTYdAoUtLYp6qySe2KE3teyZitipKNRuVYcBkoP/bB3guXN/XVKUe9mxCHXnc9C4ocyz8OmgN0g==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/emoji-regex": {
      "version": "8.0.0",
      "resolved": "https://registry.npmjs.org/emoji-regex/-/emoji-regex-8.0.0.tgz",
      "integrity": "sha512-MSjYzcWNOA0ewAHpz0MxpYFvwg6yjy1NG3xteoqz644VCo/RPgnr1/GGt+ic3iJTzQ8Eu3TdM14SawnVUmGE6A==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/enquirer": {
      "version": "2.4.1",
      "resolved": "https://registry.npmjs.org/enquirer/-/enquirer-2.4.1.tgz",
      "integrity": "sha512-rRqJg/6gd538VHvR3PSrdRBb/1Vy2YfzHqzvbhGIQpDRKIa4FgV/54b5Q1xYSxOOwKvjXweS26E0Q+nAMwp2pQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ansi-colors": "^4.1.1",
        "strip-ansi": "^6.0.1"
      },
      "engines": {
        "node": ">=8.6"
      }
    },
    "node_modules/env-paths": {
      "version": "2.2.1",
      "resolved": "https://registry.npmjs.org/env-paths/-/env-paths-2.2.1.tgz",
      "integrity": "sha512-+h1lkLKhZMTYjog1VEpJNG7NZJWcuc2DDk/qsqSTRRCOXiLjeQ1d1/udrUGhqMxUgAlwKNZ0cf2uqan5GLuS2A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/escalade": {
      "version": "3.2.0",
      "resolved": "https://registry.npmjs.org/escalade/-/escalade-3.2.0.tgz",
      "integrity": "sha512-WUj2qlxaQtO4g6Pq5c29GTcWGDyd8itL8zTlipgECz3JesAiiOKotd8JU6otB3PACgG6xkJUyVhboMS+bje/jA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/escape-string-regexp": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/escape-string-regexp/-/escape-string-regexp-4.0.0.tgz",
      "integrity": "sha512-TtpcNJ3XAzx3Gq8sWRzJaVajRs0uVxA2YAkdb1jm2YkPz4G6egUFAyA3n5vtEIZefPk5Wa4UXbKuS5fKkJWdgA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/ethereum-cryptography": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/ethereum-cryptography/-/ethereum-cryptography-1.2.0.tgz",
      "integrity": "sha512-6yFQC9b5ug6/17CQpCyE3k9eKBMdhyVjzUy1WkiuY/E4vj/SXDBbCw8QEIaXqf0Mf2SnY6RmpDcwlUmBSS0EJw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@noble/hashes": "1.2.0",
        "@noble/secp256k1": "1.7.1",
        "@scure/bip32": "1.1.5",
        "@scure/bip39": "1.1.1"
      }
    },
    "node_modules/ethereum-cryptography/node_modules/@noble/hashes": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@noble/hashes/-/hashes-1.2.0.tgz",
      "integrity": "sha512-FZfhjEDbT5GRswV3C6uvLPHMiVD6lQBmpoX5+eSiPaMTXte/IKqI5dykDxzZB/WBeK/CDuQRBWarPdi3FNY2zQ==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://paulmillr.com/funding/"
        }
      ],
      "license": "MIT"
    },
    "node_modules/ethers": {
      "version": "6.16.0",
      "resolved": "https://registry.npmjs.org/ethers/-/ethers-6.16.0.tgz",
      "integrity": "sha512-U1wulmetNymijEhpSEQ7Ct/P/Jw9/e7R1j5XIbPRydgV2DjLVMsULDlNksq3RQnFgKoLlZf88ijYtWEXcPa07A==",
      "funding": [
        {
          "type": "individual",
          "url": "https://github.com/sponsors/ethers-io/"
        },
        {
          "type": "individual",
          "url": "https://www.buymeacoffee.com/ricmoo"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@adraffy/ens-normalize": "1.10.1",
        "@noble/curves": "1.2.0",
        "@noble/hashes": "1.3.2",
        "@types/node": "22.7.5",
        "aes-js": "4.0.0-beta.5",
        "tslib": "2.7.0",
        "ws": "8.17.1"
      },
      "engines": {
        "node": ">=14.0.0"
      }
    },
    "node_modules/ethers/node_modules/@types/node": {
      "version": "22.7.5",
      "resolved": "https://registry.npmjs.org/@types/node/-/node-22.7.5.tgz",
      "integrity": "sha512-jML7s2NAzMWc//QSJ1a3prpk78cOPchGvXJsC3C6R6PSMoooztvRVQEz89gmBTBY1SPMaqo5teB4uNHPdetShQ==",
      "license": "MIT",
      "dependencies": {
        "undici-types": "~6.19.2"
      }
    },
    "node_modules/ethers/node_modules/ws": {
      "version": "8.17.1",
      "resolved": "https://registry.npmjs.org/ws/-/ws-8.17.1.tgz",
      "integrity": "sha512-6XQFvXTkbfUOZOKKILFG1PDK2NDQs4azKQl26T0YS5CxqWLgXajbPZ+h4gZekJyRqFU8pvnbAbbs/3TgRPy+GQ==",
      "license": "MIT",
      "engines": {
        "node": ">=10.0.0"
      },
      "peerDependencies": {
        "bufferutil": "^4.0.1",
        "utf-8-validate": ">=5.0.2"
      },
      "peerDependenciesMeta": {
        "bufferutil": {
          "optional": true
        },
        "utf-8-validate": {
          "optional": true
        }
      }
    },
    "node_modules/fdir": {
      "version": "6.5.0",
      "resolved": "https://registry.npmjs.org/fdir/-/fdir-6.5.0.tgz",
      "integrity": "sha512-tIbYtZbucOs0BRGqPJkshJUYdL+SDH7dVM8gjy+ERp3WAUjLEFJE+02kanyHtwjWOnwrKYBiwAmM0p4kLJAnXg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12.0.0"
      },
      "peerDependencies": {
        "picomatch": "^3 || ^4"
      },
      "peerDependenciesMeta": {
        "picomatch": {
          "optional": true
        }
      }
    },
    "node_modules/fill-range": {
      "version": "7.1.1",
      "resolved": "https://registry.npmjs.org/fill-range/-/fill-range-7.1.1.tgz",
      "integrity": "sha512-YsGpe3WHLK8ZYi4tWDg2Jy3ebRz2rXowDxnld4bkQB00cc/1Zw9AWnC0i9ztDJitivtQvaI9KaLyKrc+hBW0yg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "to-regex-range": "^5.0.1"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/find-up": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/find-up/-/find-up-5.0.0.tgz",
      "integrity": "sha512-78/PXT1wlLLDgTzDs7sjq9hzz0vXD+zn+7wypEe4fXQxCmdmqfGsEPQxmiCSQI3ajFV91bVSsvNtrJRiW6nGng==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "locate-path": "^6.0.0",
        "path-exists": "^4.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/flat": {
      "version": "5.0.2",
      "resolved": "https://registry.npmjs.org/flat/-/flat-5.0.2.tgz",
      "integrity": "sha512-b6suED+5/3rTpUBdG1gupIl8MPFCAMA0QXwmljLhvCUKcUvdE4gWky9zpuGCcXHOsz4J9wPGNWq6OKpmIzz3hQ==",
      "dev": true,
      "license": "BSD-3-Clause",
      "bin": {
        "flat": "cli.js"
      }
    },
    "node_modules/follow-redirects": {
      "version": "1.16.0",
      "resolved": "https://registry.npmjs.org/follow-redirects/-/follow-redirects-1.16.0.tgz",
      "integrity": "sha512-y5rN/uOsadFT/JfYwhxRS5R7Qce+g3zG97+JrtFZlC9klX/W5hD7iiLzScI4nZqUS7DNUdhPgw4xI8W2LuXlUw==",
      "dev": true,
      "funding": [
        {
          "type": "individual",
          "url": "https://github.com/sponsors/RubenVerborgh"
        }
      ],
      "license": "MIT",
      "engines": {
        "node": ">=4.0"
      },
      "peerDependenciesMeta": {
        "debug": {
          "optional": true
        }
      }
    },
    "node_modules/fp-ts": {
      "version": "1.19.3",
      "resolved": "https://registry.npmjs.org/fp-ts/-/fp-ts-1.19.3.tgz",
      "integrity": "sha512-H5KQDspykdHuztLTg+ajGN0Z2qUjcEf3Ybxc6hLt0k7/zPkn29XnKnxlBPyW2XIddWrGaJBzBl4VLYOtk39yZg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/fs-extra": {
      "version": "7.0.1",
      "resolved": "https://registry.npmjs.org/fs-extra/-/fs-extra-7.0.1.tgz",
      "integrity": "sha512-YJDaCJZEnBmcbw13fvdAM9AwNOJwOzrE4pqMqBq5nFiEqXUqHwlK4B+3pUw6JNvfSPtX05xFHtYy/1ni01eGCw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "graceful-fs": "^4.1.2",
        "jsonfile": "^4.0.0",
        "universalify": "^0.1.0"
      },
      "engines": {
        "node": ">=6 <7 || >=8"
      }
    },
    "node_modules/fs.realpath": {
      "version": "1.0.0",
      "resolved": "https://registry.npmjs.org/fs.realpath/-/fs.realpath-1.0.0.tgz",
      "integrity": "sha512-OO0pH2lK6a0hZnAdau5ItzHPI6pUlvI7jMVnxUQRtw4owF2wk8lOSabtGDCTP4Ggrg2MbGnWO9X8K1t4+fGMDw==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/fsevents": {
      "version": "2.3.3",
      "resolved": "https://registry.npmjs.org/fsevents/-/fsevents-2.3.3.tgz",
      "integrity": "sha512-5xoDfX+fL7faATnagmWPpbFtwh/R77WmMMqqHGS65C3vvB0YHrgF+B1YmZ3441tMj5n63k0212XNoJwzlhffQw==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": "^8.16.0 || ^10.6.0 || >=11.0.0"
      }
    },
    "node_modules/get-caller-file": {
      "version": "2.0.5",
      "resolved": "https://registry.npmjs.org/get-caller-file/-/get-caller-file-2.0.5.tgz",
      "integrity": "sha512-DyFP3BM/3YHTQOCUL/w0OZHR0lpKeGrxotcHWcqNEdnltqFwXVfhEBQ94eIo34AfQpo0rGki4cyIiftY06h2Fg==",
      "dev": true,
      "license": "ISC",
      "engines": {
        "node": "6.* || 8.* || >= 10.*"
      }
    },
    "node_modules/glob": {
      "version": "8.1.0",
      "resolved": "https://registry.npmjs.org/glob/-/glob-8.1.0.tgz",
      "integrity": "sha512-r8hpEjiQEYlF2QU0df3dS+nxxSIreXQS1qRhMJM0Q5NDdR386C7jb7Hwwod8Fgiuex+k0GFjgft18yvxm5XoCQ==",
      "deprecated": "Old versions of glob are not supported, and contain widely publicized security vulnerabilities, which have been fixed in the current version. Please update. Support for old versions may be purchased (at exorbitant rates) by contacting i@izs.me",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "fs.realpath": "^1.0.0",
        "inflight": "^1.0.4",
        "inherits": "2",
        "minimatch": "^5.0.1",
        "once": "^1.3.0"
      },
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/isaacs"
      }
    },
    "node_modules/glob-parent": {
      "version": "5.1.2",
      "resolved": "https://registry.npmjs.org/glob-parent/-/glob-parent-5.1.2.tgz",
      "integrity": "sha512-AOIgSQCepiJYwP3ARnGx+5VnTu2HBYdzbGP45eLw1vr3zB3vZLeyed1sC9hnbcOc9/SrMyM5RPQrkGz4aS9Zow==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "is-glob": "^4.0.1"
      },
      "engines": {
        "node": ">= 6"
      }
    },
    "node_modules/graceful-fs": {
      "version": "4.2.11",
      "resolved": "https://registry.npmjs.org/graceful-fs/-/graceful-fs-4.2.11.tgz",
      "integrity": "sha512-RbJ5/jmFcNNCcDV5o9eTnBLJ/HszWV0P73bc+Ff4nS/rJj+YaS6IGyiOL0VoBYX+l1Wrl3k63h/KrH+nhJ0XvQ==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/hardhat": {
      "version": "2.28.6",
      "resolved": "https://registry.npmjs.org/hardhat/-/hardhat-2.28.6.tgz",
      "integrity": "sha512-zQze7qe+8ltwHvhX5NQ8sN1N37WWZGw8L63y+2XcPxGwAjc/SMF829z3NS6o1krX0sryhAsVBK/xrwUqlsot4Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@ethereumjs/util": "^9.1.0",
        "@ethersproject/abi": "^5.1.2",
        "@nomicfoundation/edr": "0.12.0-next.23",
        "@nomicfoundation/solidity-analyzer": "^0.1.0",
        "@sentry/node": "^5.18.1",
        "adm-zip": "^0.4.16",
        "aggregate-error": "^3.0.0",
        "ansi-escapes": "^4.3.0",
        "boxen": "^5.1.2",
        "chokidar": "^4.0.0",
        "ci-info": "^2.0.0",
        "debug": "^4.1.1",
        "enquirer": "^2.3.0",
        "env-paths": "^2.2.0",
        "ethereum-cryptography": "^1.0.3",
        "find-up": "^5.0.0",
        "fp-ts": "1.19.3",
        "fs-extra": "^7.0.1",
        "immutable": "^4.0.0-rc.12",
        "io-ts": "1.10.4",
        "json-stream-stringify": "^3.1.4",
        "keccak": "^3.0.2",
        "lodash": "^4.17.11",
        "micro-eth-signer": "^0.14.0",
        "mnemonist": "^0.38.0",
        "mocha": "^10.0.0",
        "p-map": "^4.0.0",
        "picocolors": "^1.1.0",
        "raw-body": "^2.4.1",
        "resolve": "1.17.0",
        "semver": "^6.3.0",
        "solc": "0.8.26",
        "source-map-support": "^0.5.13",
        "stacktrace-parser": "^0.1.10",
        "tinyglobby": "^0.2.6",
        "tsort": "0.0.1",
        "undici": "^5.14.0",
        "uuid": "^8.3.2",
        "ws": "^7.4.6"
      },
      "bin": {
        "hardhat": "internal/cli/bootstrap.js"
      },
      "peerDependencies": {
        "ts-node": "*",
        "typescript": "*"
      },
      "peerDependenciesMeta": {
        "ts-node": {
          "optional": true
        },
        "typescript": {
          "optional": true
        }
      }
    },
    "node_modules/has-flag": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/has-flag/-/has-flag-4.0.0.tgz",
      "integrity": "sha512-EykJT/Q1KjTWctppgIAgfSO0tKVuZUjhgMr17kqTumMl6Afv3EISleU7qZUzoXDFTAHTDC4NOoG/ZxU3EvlMPQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/hash.js": {
      "version": "1.1.7",
      "resolved": "https://registry.npmjs.org/hash.js/-/hash.js-1.1.7.tgz",
      "integrity": "sha512-taOaskGt4z4SOANNseOviYDvjEJinIkRgmp7LbKP2YTTmVxWBl87s/uzK9r+44BclBSp2X7K1hqeNfz9JbBeXA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "inherits": "^2.0.3",
        "minimalistic-assert": "^1.0.1"
      }
    },
    "node_modules/he": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/he/-/he-1.2.0.tgz",
      "integrity": "sha512-F/1DnUGPopORZi0ni+CvrCgHQ5FyEAHRLSApuYWMmrbSwoN2Mn/7k+Gl38gJnR7yyDZk6WLXwiGod1JOWNDKGw==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "he": "bin/he"
      }
    },
    "node_modules/hmac-drbg": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/hmac-drbg/-/hmac-drbg-1.0.1.tgz",
      "integrity": "sha512-Tti3gMqLdZfhOQY1Mzf/AanLiqh1WTiJgEj26ZuYQ9fbkLomzGchCws4FyrSd4VkpBfiNhaE1On+lOz894jvXg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "hash.js": "^1.0.3",
        "minimalistic-assert": "^1.0.0",
        "minimalistic-crypto-utils": "^1.0.1"
      }
    },
    "node_modules/http-errors": {
      "version": "2.0.1",
      "resolved": "https://registry.npmjs.org/http-errors/-/http-errors-2.0.1.tgz",
      "integrity": "sha512-4FbRdAX+bSdmo4AUFuS0WNiPz8NgFt+r8ThgNWmlrjQjt1Q7ZR9+zTlce2859x4KSXrwIsaeTqDoKQmtP8pLmQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "depd": "~2.0.0",
        "inherits": "~2.0.4",
        "setprototypeof": "~1.2.0",
        "statuses": "~2.0.2",
        "toidentifier": "~1.0.1"
      },
      "engines": {
        "node": ">= 0.8"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/express"
      }
    },
    "node_modules/https-proxy-agent": {
      "version": "5.0.1",
      "resolved": "https://registry.npmjs.org/https-proxy-agent/-/https-proxy-agent-5.0.1.tgz",
      "integrity": "sha512-dFcAjpTQFgoLMzC2VwU+C/CbS7uRL0lWmxDITmqm7C+7F0Odmj6s9l6alZc6AELXhrnggM2CeWSXHGOdX2YtwA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "agent-base": "6",
        "debug": "4"
      },
      "engines": {
        "node": ">= 6"
      }
    },
    "node_modules/iconv-lite": {
      "version": "0.4.24",
      "resolved": "https://registry.npmjs.org/iconv-lite/-/iconv-lite-0.4.24.tgz",
      "integrity": "sha512-v3MXnZAcvnywkTUEZomIActle7RXXeedOR31wwl7VlyoXO4Qi9arvSenNQWne1TcRwhCL1HwLI21bEqdpj8/rA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "safer-buffer": ">= 2.1.2 < 3"
      },
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/immutable": {
      "version": "4.3.8",
      "resolved": "https://registry.npmjs.org/immutable/-/immutable-4.3.8.tgz",
      "integrity": "sha512-d/Ld9aLbKpNwyl0KiM2CT1WYvkitQ1TSvmRtkcV8FKStiDoA7Slzgjmb/1G2yhKM1p0XeNOieaTbFZmU1d3Xuw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/indent-string": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/indent-string/-/indent-string-4.0.0.tgz",
      "integrity": "sha512-EdDDZu4A2OyIK7Lr/2zG+w5jmbuk1DVBnEwREQvBzspBJkCEbRa8GxU1lghYcaGJCnRWibjDXlq779X1/y5xwg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/inflight": {
      "version": "1.0.6",
      "resolved": "https://registry.npmjs.org/inflight/-/inflight-1.0.6.tgz",
      "integrity": "sha512-k92I/b08q4wvFscXCLvqfsHCrjrF7yiXsQuIVvVE7N82W3+aqpzuUdBbfhWcy/FZR3/4IgflMgKLOsvPDrGCJA==",
      "deprecated": "This module is not supported, and leaks memory. Do not use it. Check out lru-cache if you want a good and tested way to coalesce async requests by a key value, which is much more comprehensive and powerful.",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "once": "^1.3.0",
        "wrappy": "1"
      }
    },
    "node_modules/inherits": {
      "version": "2.0.4",
      "resolved": "https://registry.npmjs.org/inherits/-/inherits-2.0.4.tgz",
      "integrity": "sha512-k/vGaX4/Yla3WzyMCvTQOXYeIHvqOKtnqBduzTHpzpQZzAskKMhZ2K+EnBiSM9zGSoIFeMpXKxa4dYeZIQqewQ==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/io-ts": {
      "version": "1.10.4",
      "resolved": "https://registry.npmjs.org/io-ts/-/io-ts-1.10.4.tgz",
      "integrity": "sha512-b23PteSnYXSONJ6JQXRAlvJhuw8KOtkqa87W4wDtvMrud/DTJd5X+NpOOI+O/zZwVq6v0VLAaJ+1EDViKEuN9g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "fp-ts": "^1.0.0"
      }
    },
    "node_modules/is-binary-path": {
      "version": "2.1.0",
      "resolved": "https://registry.npmjs.org/is-binary-path/-/is-binary-path-2.1.0.tgz",
      "integrity": "sha512-ZMERYes6pDydyuGidse7OsHxtbI7WVeUEozgR/g7rd0xUimYNlvZRE/K2MgZTjWy725IfelLeVcEM97mmtRGXw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "binary-extensions": "^2.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/is-extglob": {
      "version": "2.1.1",
      "resolved": "https://registry.npmjs.org/is-extglob/-/is-extglob-2.1.1.tgz",
      "integrity": "sha512-SbKbANkN603Vi4jEZv49LeVJMn4yGwsbzZworEoyEiutsN3nJYdbO36zfhGJ6QEDpOZIFkDtnq5JRxmvl3jsoQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/is-fullwidth-code-point": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/is-fullwidth-code-point/-/is-fullwidth-code-point-3.0.0.tgz",
      "integrity": "sha512-zymm5+u+sCsSWyD9qNaejV3DFvhCKclKdizYaJUuHA83RLjb7nSuGnddCHGv0hk+KY7BMAlsWeK4Ueg6EV6XQg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/is-glob": {
      "version": "4.0.3",
      "resolved": "https://registry.npmjs.org/is-glob/-/is-glob-4.0.3.tgz",
      "integrity": "sha512-xelSayHH36ZgE7ZWhli7pW34hNbNl8Ojv5KVmkJD4hBdD3th8Tfk9vYasLM+mXWOZhFkgZfxhLSnrwRr4elSSg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "is-extglob": "^2.1.1"
      },
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/is-number": {
      "version": "7.0.0",
      "resolved": "https://registry.npmjs.org/is-number/-/is-number-7.0.0.tgz",
      "integrity": "sha512-41Cifkg6e8TylSpdtTpeLVMqvSBEVzTttHvERD741+pnZ8ANv0004MRL43QKPDlK9cGvNp6NZWZUBlbGXYxxng==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.12.0"
      }
    },
    "node_modules/is-plain-obj": {
      "version": "2.1.0",
      "resolved": "https://registry.npmjs.org/is-plain-obj/-/is-plain-obj-2.1.0.tgz",
      "integrity": "sha512-YWnfyRwxL/+SsrWYfOpUtz5b3YD+nyfkHvjbcanzk8zgyO4ASD67uVMRt8k5bM4lLMDnXfriRhOpemw+NfT1eA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/is-unicode-supported": {
      "version": "0.1.0",
      "resolved": "https://registry.npmjs.org/is-unicode-supported/-/is-unicode-supported-0.1.0.tgz",
      "integrity": "sha512-knxG2q4UC3u8stRGyAVJCOdxFmv5DZiRcdlIaAQXAbSfJya+OhopNotLQrstBhququ4ZpuKbDc/8S6mgXgPFPw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/js-sha3": {
      "version": "0.8.0",
      "resolved": "https://registry.npmjs.org/js-sha3/-/js-sha3-0.8.0.tgz",
      "integrity": "sha512-gF1cRrHhIzNfToc802P800N8PpXS+evLLXfsVpowqmAFR9uwbi89WvXg2QspOmXL8QL86J4T1EpFu+yUkwJY3Q==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/js-yaml": {
      "version": "4.1.1",
      "resolved": "https://registry.npmjs.org/js-yaml/-/js-yaml-4.1.1.tgz",
      "integrity": "sha512-qQKT4zQxXl8lLwBtHMWwaTcGfFOZviOJet3Oy/xmGk2gZH677CJM9EvtfdSkgWcATZhj/55JZ0rmy3myCT5lsA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "argparse": "^2.0.1"
      },
      "bin": {
        "js-yaml": "bin/js-yaml.js"
      }
    },
    "node_modules/json-stream-stringify": {
      "version": "3.1.6",
      "resolved": "https://registry.npmjs.org/json-stream-stringify/-/json-stream-stringify-3.1.6.tgz",
      "integrity": "sha512-x7fpwxOkbhFCaJDJ8vb1fBY3DdSa4AlITaz+HHILQJzdPMnHEFjxPwVUi1ALIbcIxDE0PNe/0i7frnY8QnBQog==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=7.10.1"
      }
    },
    "node_modules/jsonfile": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/jsonfile/-/jsonfile-4.0.0.tgz",
      "integrity": "sha512-m6F1R3z8jjlf2imQHS2Qez5sjKWQzbuuhuJ/FKYFRZvPE3PuHcSMVZzfsLhGVOkfd20obL5SWEBew5ShlquNxg==",
      "dev": true,
      "license": "MIT",
      "optionalDependencies": {
        "graceful-fs": "^4.1.6"
      }
    },
    "node_modules/keccak": {
      "version": "3.0.4",
      "resolved": "https://registry.npmjs.org/keccak/-/keccak-3.0.4.tgz",
      "integrity": "sha512-3vKuW0jV8J3XNTzvfyicFR5qvxrSAGl7KIhvgOu5cmWwM7tZRj3fMbj/pfIf4be7aznbc+prBWGjywox/g2Y6Q==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "dependencies": {
        "node-addon-api": "^2.0.0",
        "node-gyp-build": "^4.2.0",
        "readable-stream": "^3.6.0"
      },
      "engines": {
        "node": ">=10.0.0"
      }
    },
    "node_modules/locate-path": {
      "version": "6.0.0",
      "resolved": "https://registry.npmjs.org/locate-path/-/locate-path-6.0.0.tgz",
      "integrity": "sha512-iPZK6eYjbxRu3uB4/WZ3EsEIMJFMqAoopl3R+zuq0UjcAm/MO6KCweDgPfP3elTztoKP3KtnVHxTn2NHBSDVUw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "p-locate": "^5.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/lodash": {
      "version": "4.18.1",
      "resolved": "https://registry.npmjs.org/lodash/-/lodash-4.18.1.tgz",
      "integrity": "sha512-dMInicTPVE8d1e5otfwmmjlxkZoUpiVLwyeTdUsi/Caj/gfzzblBcCE5sRHV/AsjuCmxWrte2TNGSYuCeCq+0Q==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/log-symbols": {
      "version": "4.1.0",
      "resolved": "https://registry.npmjs.org/log-symbols/-/log-symbols-4.1.0.tgz",
      "integrity": "sha512-8XPvpAA8uyhfteu8pIvQxpJZ7SYYdpUivZpGy6sFsBuKRY/7rQGavedeB8aK+Zkyq6upMFVL/9AW6vOYzfRyLg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "chalk": "^4.1.0",
        "is-unicode-supported": "^0.1.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/lru_map": {
      "version": "0.3.3",
      "resolved": "https://registry.npmjs.org/lru_map/-/lru_map-0.3.3.tgz",
      "integrity": "sha512-Pn9cox5CsMYngeDbmChANltQl+5pi6XmTrraMSzhPmMBbmgcxmqWry0U3PGapCU1yB4/LqCcom7qhHZiF/jGfQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/memorystream": {
      "version": "0.3.1",
      "resolved": "https://registry.npmjs.org/memorystream/-/memorystream-0.3.1.tgz",
      "integrity": "sha512-S3UwM3yj5mtUSEfP41UZmt/0SCoVYUcU1rkXv+BQ5Ig8ndL4sPoJNBUJERafdPb5jjHJGuMgytgKvKIf58XNBw==",
      "dev": true,
      "engines": {
        "node": ">= 0.10.0"
      }
    },
    "node_modules/micro-eth-signer": {
      "version": "0.14.0",
      "resolved": "https://registry.npmjs.org/micro-eth-signer/-/micro-eth-signer-0.14.0.tgz",
      "integrity": "sha512-5PLLzHiVYPWClEvZIXXFu5yutzpadb73rnQCpUqIHu3No3coFuWQNfE5tkBQJ7djuLYl6aRLaS0MgWJYGoqiBw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@noble/curves": "~1.8.1",
        "@noble/hashes": "~1.7.1",
        "micro-packed": "~0.7.2"
      }
    },
    "node_modules/micro-eth-signer/node_modules/@noble/curves": {
      "version": "1.8.2",
      "resolved": "https://registry.npmjs.org/@noble/curves/-/curves-1.8.2.tgz",
      "integrity": "sha512-vnI7V6lFNe0tLAuJMu+2sX+FcL14TaCWy1qiczg1VwRmPrpQCdq5ESXQMqUc2tluRNf6irBXrWbl1mGN8uaU/g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@noble/hashes": "1.7.2"
      },
      "engines": {
        "node": "^14.21.3 || >=16"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/micro-eth-signer/node_modules/@noble/hashes": {
      "version": "1.7.2",
      "resolved": "https://registry.npmjs.org/@noble/hashes/-/hashes-1.7.2.tgz",
      "integrity": "sha512-biZ0NUSxyjLLqo6KxEJ1b+C2NAx0wtDoFvCaXHGgUkeHzf3Xc1xKumFKREuT7f7DARNZ/slvYUwFG6B0f2b6hQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "^14.21.3 || >=16"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/micro-packed": {
      "version": "0.7.3",
      "resolved": "https://registry.npmjs.org/micro-packed/-/micro-packed-0.7.3.tgz",
      "integrity": "sha512-2Milxs+WNC00TRlem41oRswvw31146GiSaoCT7s3Xi2gMUglW5QBeqlQaZeHr5tJx9nm3i57LNXPqxOOaWtTYg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@scure/base": "~1.2.5"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/micro-packed/node_modules/@scure/base": {
      "version": "1.2.6",
      "resolved": "https://registry.npmjs.org/@scure/base/-/base-1.2.6.tgz",
      "integrity": "sha512-g/nm5FgUa//MCj1gV09zTJTaM6KBAHqLN907YVQqf7zC49+DcO4B1so4ZX07Ef10Twr6nuqYEH9GEggFXA4Fmg==",
      "dev": true,
      "license": "MIT",
      "funding": {
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/minimalistic-assert": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/minimalistic-assert/-/minimalistic-assert-1.0.1.tgz",
      "integrity": "sha512-UtJcAD4yEaGtjPezWuO9wC4nwUnVH/8/Im3yEHQP4b67cXlD/Qr9hdITCU1xDbSEXg2XKNaP8jsReV7vQd00/A==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/minimalistic-crypto-utils": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/minimalistic-crypto-utils/-/minimalistic-crypto-utils-1.0.1.tgz",
      "integrity": "sha512-JIYlbt6g8i5jKfJ3xz7rF0LXmv2TkDxBLUkiBeZ7bAx4GnnNMr8xFpGnOxn6GhTEHx3SjRrZEoU+j04prX1ktg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/minimatch": {
      "version": "5.1.9",
      "resolved": "https://registry.npmjs.org/minimatch/-/minimatch-5.1.9.tgz",
      "integrity": "sha512-7o1wEA2RyMP7Iu7GNba9vc0RWWGACJOCZBJX2GJWip0ikV+wcOsgVuY9uE8CPiyQhkGFSlhuSkZPavN7u1c2Fw==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "brace-expansion": "^2.0.1"
      },
      "engines": {
        "node": ">=10"
      }
    },
    "node_modules/mnemonist": {
      "version": "0.38.5",
      "resolved": "https://registry.npmjs.org/mnemonist/-/mnemonist-0.38.5.tgz",
      "integrity": "sha512-bZTFT5rrPKtPJxj8KSV0WkPyNxl72vQepqqVUAW2ARUpUSF2qXMB6jZj7hW5/k7C1rtpzqbD/IIbJwLXUjCHeg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "obliterator": "^2.0.0"
      }
    },
    "node_modules/mocha": {
      "version": "10.8.2",
      "resolved": "https://registry.npmjs.org/mocha/-/mocha-10.8.2.tgz",
      "integrity": "sha512-VZlYo/WE8t1tstuRmqgeyBgCbJc/lEdopaa+axcKzTBJ+UIdlAB9XnmvTCAH4pwR4ElNInaedhEBmZD8iCSVEg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ansi-colors": "^4.1.3",
        "browser-stdout": "^1.3.1",
        "chokidar": "^3.5.3",
        "debug": "^4.3.5",
        "diff": "^5.2.0",
        "escape-string-regexp": "^4.0.0",
        "find-up": "^5.0.0",
        "glob": "^8.1.0",
        "he": "^1.2.0",
        "js-yaml": "^4.1.0",
        "log-symbols": "^4.1.0",
        "minimatch": "^5.1.6",
        "ms": "^2.1.3",
        "serialize-javascript": "^6.0.2",
        "strip-json-comments": "^3.1.1",
        "supports-color": "^8.1.1",
        "workerpool": "^6.5.1",
        "yargs": "^16.2.0",
        "yargs-parser": "^20.2.9",
        "yargs-unparser": "^2.0.0"
      },
      "bin": {
        "_mocha": "bin/_mocha",
        "mocha": "bin/mocha.js"
      },
      "engines": {
        "node": ">= 14.0.0"
      }
    },
    "node_modules/mocha/node_modules/chokidar": {
      "version": "3.6.0",
      "resolved": "https://registry.npmjs.org/chokidar/-/chokidar-3.6.0.tgz",
      "integrity": "sha512-7VT13fmjotKpGipCW9JEQAusEPE+Ei8nl6/g4FBAmIm0GOOLMua9NDDo/DWp0ZAxCr3cPq5ZpBqmPAQgDda2Pw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "anymatch": "~3.1.2",
        "braces": "~3.0.2",
        "glob-parent": "~5.1.2",
        "is-binary-path": "~2.1.0",
        "is-glob": "~4.0.1",
        "normalize-path": "~3.0.0",
        "readdirp": "~3.6.0"
      },
      "engines": {
        "node": ">= 8.10.0"
      },
      "funding": {
        "url": "https://paulmillr.com/funding/"
      },
      "optionalDependencies": {
        "fsevents": "~2.3.2"
      }
    },
    "node_modules/mocha/node_modules/picomatch": {
      "version": "2.3.2",
      "resolved": "https://registry.npmjs.org/picomatch/-/picomatch-2.3.2.tgz",
      "integrity": "sha512-V7+vQEJ06Z+c5tSye8S+nHUfI51xoXIXjHQ99cQtKUkQqqO1kO/KCJUfZXuB47h/YBlDhah2H3hdUGXn8ie0oA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8.6"
      },
      "funding": {
        "url": "https://github.com/sponsors/jonschlinkert"
      }
    },
    "node_modules/mocha/node_modules/readdirp": {
      "version": "3.6.0",
      "resolved": "https://registry.npmjs.org/readdirp/-/readdirp-3.6.0.tgz",
      "integrity": "sha512-hOS089on8RduqdbhvQ5Z37A0ESjsqz6qnRcffsMU3495FuTdqSm+7bhJ29JvIOsBDEEnan5DPu9t3To9VRlMzA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "picomatch": "^2.2.1"
      },
      "engines": {
        "node": ">=8.10.0"
      }
    },
    "node_modules/mocha/node_modules/supports-color": {
      "version": "8.1.1",
      "resolved": "https://registry.npmjs.org/supports-color/-/supports-color-8.1.1.tgz",
      "integrity": "sha512-MpUEN2OodtUzxvKQl72cUF7RQ5EiHsGvSsVG0ia9c5RbWGL2CI4C7EpPS8UTBIplnlzZiNuV56w+FuNxy3ty2Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "has-flag": "^4.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/chalk/supports-color?sponsor=1"
      }
    },
    "node_modules/ms": {
      "version": "2.1.3",
      "resolved": "https://registry.npmjs.org/ms/-/ms-2.1.3.tgz",
      "integrity": "sha512-6FlzubTLZG3J2a/NVCAleEhjzq5oxgHyaCU9yYXvcLsvoVaHJq/s5xXI6/XXP6tz7R9xAOtHnSO/tXtF3WRTlA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/node-addon-api": {
      "version": "2.0.2",
      "resolved": "https://registry.npmjs.org/node-addon-api/-/node-addon-api-2.0.2.tgz",
      "integrity": "sha512-Ntyt4AIXyaLIuMHF6IOoTakB3K+RWxwtsHNRxllEoA6vPwP9o4866g6YWDLUdnucilZhmkxiHwHr11gAENw+QA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/node-gyp-build": {
      "version": "4.8.4",
      "resolved": "https://registry.npmjs.org/node-gyp-build/-/node-gyp-build-4.8.4.tgz",
      "integrity": "sha512-LA4ZjwlnUblHVgq0oBF3Jl/6h/Nvs5fzBLwdEF4nuxnFdsfajde4WfxtJr3CaiH+F6ewcIB/q4jQ4UzPyid+CQ==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "node-gyp-build": "bin.js",
        "node-gyp-build-optional": "optional.js",
        "node-gyp-build-test": "build-test.js"
      }
    },
    "node_modules/normalize-path": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/normalize-path/-/normalize-path-3.0.0.tgz",
      "integrity": "sha512-6eZs5Ls3WtCisHWp9S2GUy8dqkpGi4BVSz3GaqiE6ezub0512ESztXUwUB6C6IKbQkY2Pnb/mD4WYojCRwcwLA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/obliterator": {
      "version": "2.0.5",
      "resolved": "https://registry.npmjs.org/obliterator/-/obliterator-2.0.5.tgz",
      "integrity": "sha512-42CPE9AhahZRsMNslczq0ctAEtqk8Eka26QofnqC346BZdHDySk3LWka23LI7ULIw11NmltpiLagIq8gBozxTw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/once": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/once/-/once-1.4.0.tgz",
      "integrity": "sha512-lNaJgI+2Q5URQBkccEKHTQOPaXdUxnZZElQTZY0MFUAuaEqe1E+Nyvgdz/aIyNi6Z9MzO5dv1H8n58/GELp3+w==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "wrappy": "1"
      }
    },
    "node_modules/os-tmpdir": {
      "version": "1.0.2",
      "resolved": "https://registry.npmjs.org/os-tmpdir/-/os-tmpdir-1.0.2.tgz",
      "integrity": "sha512-D2FR03Vir7FIu45XBY20mTb+/ZSWB00sjU9jdQXt83gDrI4Ztz5Fs7/yy74g2N5SVQY4xY1qDr4rNddwYRVX0g==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/p-limit": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/p-limit/-/p-limit-3.1.0.tgz",
      "integrity": "sha512-TYOanM3wGwNGsZN2cVTYPArw454xnXj5qmWF1bEoAc4+cU/ol7GVh7odevjp1FNHduHc3KZMcFduxU5Xc6uJRQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "yocto-queue": "^0.1.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/p-locate": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/p-locate/-/p-locate-5.0.0.tgz",
      "integrity": "sha512-LaNjtRWUBY++zB5nE/NwcaoMylSPk+S+ZHNB1TzdbMJMny6dynpAGt7X/tl/QYq3TIeE6nxHppbo2LGymrG5Pw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "p-limit": "^3.0.2"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/p-map": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/p-map/-/p-map-4.0.0.tgz",
      "integrity": "sha512-/bjOqmgETBYB5BoEeGVea8dmvHb2m9GLy1E9W43yeyfP6QQCZGFNa+XRceJEuDB6zqr+gKpIAmlLebMpykw/MQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "aggregate-error": "^3.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/path-exists": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/path-exists/-/path-exists-4.0.0.tgz",
      "integrity": "sha512-ak9Qy5Q7jYb2Wwcey5Fpvg2KoAc/ZIhLSLOSBmRmygPsGwkVVt0fZa0qrtMz+m6tJTAHfZQ8FnmB4MG4LWy7/w==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/path-parse": {
      "version": "1.0.7",
      "resolved": "https://registry.npmjs.org/path-parse/-/path-parse-1.0.7.tgz",
      "integrity": "sha512-LDJzPVEEEPR+y48z93A0Ed0yXb8pAByGWo/k5YYdYgpY2/2EsOsksJrq7lOHxryrVOn1ejG6oAp8ahvOIQD8sw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/picocolors": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/picocolors/-/picocolors-1.1.1.tgz",
      "integrity": "sha512-xceH2snhtb5M9liqDsmEw56le376mTZkEX/jEb/RxNFyegNul7eNslCXP9FDj/Lcu0X8KEyMceP2ntpaHrDEVA==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/picomatch": {
      "version": "4.0.4",
      "resolved": "https://registry.npmjs.org/picomatch/-/picomatch-4.0.4.tgz",
      "integrity": "sha512-QP88BAKvMam/3NxH6vj2o21R6MjxZUAd6nlwAS/pnGvN9IVLocLHxGYIzFhg6fUQ+5th6P4dv4eW9jX3DSIj7A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/jonschlinkert"
      }
    },
    "node_modules/randombytes": {
      "version": "2.1.0",
      "resolved": "https://registry.npmjs.org/randombytes/-/randombytes-2.1.0.tgz",
      "integrity": "sha512-vYl3iOX+4CKUWuxGi9Ukhie6fsqXqS9FE2Zaic4tNFD2N2QQaXOMFbuKK4QmDHC0JO6B1Zp41J0LpT0oR68amQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "safe-buffer": "^5.1.0"
      }
    },
    "node_modules/raw-body": {
      "version": "2.5.3",
      "resolved": "https://registry.npmjs.org/raw-body/-/raw-body-2.5.3.tgz",
      "integrity": "sha512-s4VSOf6yN0rvbRZGxs8Om5CWj6seneMwK3oDb4lWDH0UPhWcxwOWw5+qk24bxq87szX1ydrwylIOp2uG1ojUpA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "bytes": "~3.1.2",
        "http-errors": "~2.0.1",
        "iconv-lite": "~0.4.24",
        "unpipe": "~1.0.0"
      },
      "engines": {
        "node": ">= 0.8"
      }
    },
    "node_modules/readable-stream": {
      "version": "3.6.2",
      "resolved": "https://registry.npmjs.org/readable-stream/-/readable-stream-3.6.2.tgz",
      "integrity": "sha512-9u/sniCrY3D5WdsERHzHE4G2YCXqoG5FTHUiCC4SIbr6XcLZBY05ya9EKjYek9O5xOAwjGq+1JdGBAS7Q9ScoA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "inherits": "^2.0.3",
        "string_decoder": "^1.1.1",
        "util-deprecate": "^1.0.1"
      },
      "engines": {
        "node": ">= 6"
      }
    },
    "node_modules/readdirp": {
      "version": "4.1.2",
      "resolved": "https://registry.npmjs.org/readdirp/-/readdirp-4.1.2.tgz",
      "integrity": "sha512-GDhwkLfywWL2s6vEjyhri+eXmfH6j1L7JE27WhqLeYzoh/A3DBaYGEj2H/HFZCn/kMfim73FXxEJTw06WtxQwg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 14.18.0"
      },
      "funding": {
        "type": "individual",
        "url": "https://paulmillr.com/funding/"
      }
    },
    "node_modules/require-directory": {
      "version": "2.1.1",
      "resolved": "https://registry.npmjs.org/require-directory/-/require-directory-2.1.1.tgz",
      "integrity": "sha512-fGxEI7+wsG9xrvdjsrlmL22OMTTiHRwAMroiEeMgq8gzoLC/PQr7RsRDSTLUg/bZAZtF+TVIkHc6/4RIKrui+Q==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/resolve": {
      "version": "1.17.0",
      "resolved": "https://registry.npmjs.org/resolve/-/resolve-1.17.0.tgz",
      "integrity": "sha512-ic+7JYiV8Vi2yzQGFWOkiZD5Z9z7O2Zhm9XMaTxdJExKasieFCr+yXZ/WmXsckHiKl12ar0y6XiXDx3m4RHn1w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "path-parse": "^1.0.6"
      },
      "funding": {
        "url": "https://github.com/sponsors/ljharb"
      }
    },
    "node_modules/safe-buffer": {
      "version": "5.2.1",
      "resolved": "https://registry.npmjs.org/safe-buffer/-/safe-buffer-5.2.1.tgz",
      "integrity": "sha512-rp3So07KcdmmKbGvgaNxQSJr7bGVSVk5S9Eq1F+ppbRo70+YeaDxkw5Dd8NPN+GD6bjnYm2VuPuCXmpuYvmCXQ==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/feross"
        },
        {
          "type": "patreon",
          "url": "https://www.patreon.com/feross"
        },
        {
          "type": "consulting",
          "url": "https://feross.org/support"
        }
      ],
      "license": "MIT"
    },
    "node_modules/safer-buffer": {
      "version": "2.1.2",
      "resolved": "https://registry.npmjs.org/safer-buffer/-/safer-buffer-2.1.2.tgz",
      "integrity": "sha512-YZo3K82SD7Riyi0E1EQPojLz7kpepnSQI9IyPbHHg1XXXevb5dJI7tpyN2ADxGcQbHG7vcyRHk0cbwqcQriUtg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/semver": {
      "version": "6.3.1",
      "resolved": "https://registry.npmjs.org/semver/-/semver-6.3.1.tgz",
      "integrity": "sha512-BR7VvDCVHO+q2xBEWskxS6DJE1qRnb7DxzUrogb71CWoSficBxYsiAGd+Kl0mmq/MprG9yArRkyrQxTO6XjMzA==",
      "dev": true,
      "license": "ISC",
      "bin": {
        "semver": "bin/semver.js"
      }
    },
    "node_modules/serialize-javascript": {
      "version": "6.0.2",
      "resolved": "https://registry.npmjs.org/serialize-javascript/-/serialize-javascript-6.0.2.tgz",
      "integrity": "sha512-Saa1xPByTTq2gdeFZYLLo+RFE35NHZkAbqZeWNd3BpzppeVisAqpDjcp8dyf6uIvEqJRd46jemmyA4iFIeVk8g==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "randombytes": "^2.1.0"
      }
    },
    "node_modules/setprototypeof": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/setprototypeof/-/setprototypeof-1.2.0.tgz",
      "integrity": "sha512-E5LDX7Wrp85Kil5bhZv46j8jOeboKq5JMmYM3gVGdGH8xFpPWXUMsNrlODCrkoxMEeNi/XZIwuRvY4XNwYMJpw==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/solc": {
      "version": "0.8.26",
      "resolved": "https://registry.npmjs.org/solc/-/solc-0.8.26.tgz",
      "integrity": "sha512-yiPQNVf5rBFHwN6SIf3TUUvVAFKcQqmSUFeq+fb6pNRCo0ZCgpYOZDi3BVoezCPIAcKrVYd/qXlBLUP9wVrZ9g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "command-exists": "^1.2.8",
        "commander": "^8.1.0",
        "follow-redirects": "^1.12.1",
        "js-sha3": "0.8.0",
        "memorystream": "^0.3.1",
        "semver": "^5.5.0",
        "tmp": "0.0.33"
      },
      "bin": {
        "solcjs": "solc.js"
      },
      "engines": {
        "node": ">=10.0.0"
      }
    },
    "node_modules/solc/node_modules/semver": {
      "version": "5.7.2",
      "resolved": "https://registry.npmjs.org/semver/-/semver-5.7.2.tgz",
      "integrity": "sha512-cBznnQ9KjJqU67B52RMC65CMarK2600WFnbkcaiwWq3xy/5haFJlshgnpjovMVJ+Hff49d8GEn0b87C5pDQ10g==",
      "dev": true,
      "license": "ISC",
      "bin": {
        "semver": "bin/semver"
      }
    },
    "node_modules/source-map": {
      "version": "0.6.1",
      "resolved": "https://registry.npmjs.org/source-map/-/source-map-0.6.1.tgz",
      "integrity": "sha512-UjgapumWlbMhkBgzT7Ykc5YXUT46F0iKu8SGXq0bcwP5dz/h0Plj6enJqjz1Zbq2l5WaqYnrVbwWOWMyF3F47g==",
      "dev": true,
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/source-map-support": {
      "version": "0.5.21",
      "resolved": "https://registry.npmjs.org/source-map-support/-/source-map-support-0.5.21.tgz",
      "integrity": "sha512-uBHU3L3czsIyYXKX88fdrGovxdSCoTGDRZ6SYXtSRxLZUzHg5P/66Ht6uoUlHu9EZod+inXhKo3qQgwXUT/y1w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "buffer-from": "^1.0.0",
        "source-map": "^0.6.0"
      }
    },
    "node_modules/stacktrace-parser": {
      "version": "0.1.11",
      "resolved": "https://registry.npmjs.org/stacktrace-parser/-/stacktrace-parser-0.1.11.tgz",
      "integrity": "sha512-WjlahMgHmCJpqzU8bIBy4qtsZdU9lRlcZE3Lvyej6t4tuOuv1vk57OW3MBrj6hXBFx/nNoC9MPMTcr5YA7NQbg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "type-fest": "^0.7.1"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/stacktrace-parser/node_modules/type-fest": {
      "version": "0.7.1",
      "resolved": "https://registry.npmjs.org/type-fest/-/type-fest-0.7.1.tgz",
      "integrity": "sha512-Ne2YiiGN8bmrmJJEuTWTLJR32nh/JdL1+PSicowtNb0WFpn59GK8/lfD61bVtzguz7b3PBt74nxpv/Pw5po5Rg==",
      "dev": true,
      "license": "(MIT OR CC0-1.0)",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/statuses": {
      "version": "2.0.2",
      "resolved": "https://registry.npmjs.org/statuses/-/statuses-2.0.2.tgz",
      "integrity": "sha512-DvEy55V3DB7uknRo+4iOGT5fP1slR8wQohVdknigZPMpMstaKJQWhwiYBACJE3Ul2pTnATihhBYnRhZQHGBiRw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 0.8"
      }
    },
    "node_modules/string_decoder": {
      "version": "1.3.0",
      "resolved": "https://registry.npmjs.org/string_decoder/-/string_decoder-1.3.0.tgz",
      "integrity": "sha512-hkRX8U1WjJFd8LsDJ2yQ/wWWxaopEsABU1XfkM8A+j0+85JAGppt16cr1Whg6KIbb4okU6Mql6BOj+uup/wKeA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "safe-buffer": "~5.2.0"
      }
    },
    "node_modules/string-width": {
      "version": "4.2.3",
      "resolved": "https://registry.npmjs.org/string-width/-/string-width-4.2.3.tgz",
      "integrity": "sha512-wKyQRQpjJ0sIp62ErSZdGsjMJWsap5oRNihHhu6G7JVO/9jIB6UyevL+tXuOqrng8j/cxKTWyWUwvSTriiZz/g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "emoji-regex": "^8.0.0",
        "is-fullwidth-code-point": "^3.0.0",
        "strip-ansi": "^6.0.1"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/strip-ansi": {
      "version": "6.0.1",
      "resolved": "https://registry.npmjs.org/strip-ansi/-/strip-ansi-6.0.1.tgz",
      "integrity": "sha512-Y38VPSHcqkFrCpFnQ9vuSXmquuv5oXOKpGeT6aGrr3o3Gc9AlVa6JBfUSOCnbxGGZF+/0ooI7KrPuUSztUdU5A==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ansi-regex": "^5.0.1"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/strip-json-comments": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/strip-json-comments/-/strip-json-comments-3.1.1.tgz",
      "integrity": "sha512-6fPc+R4ihwqP6N/aIv2f1gMH8lOVtWQHoqC4yK6oSDVVocumAsfCqjkXnqiYMhmMwS/mEHLp7Vehlt3ql6lEig==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/supports-color": {
      "version": "7.2.0",
      "resolved": "https://registry.npmjs.org/supports-color/-/supports-color-7.2.0.tgz",
      "integrity": "sha512-qpCAvRl9stuOHveKsn7HncJRvv501qIacKzQlO/+Lwxc9+0q2wLyv4Dfvt80/DPn2pqOBsJdDiogXGR9+OvwRw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "has-flag": "^4.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/tinyglobby": {
      "version": "0.2.16",
      "resolved": "https://registry.npmjs.org/tinyglobby/-/tinyglobby-0.2.16.tgz",
      "integrity": "sha512-pn99VhoACYR8nFHhxqix+uvsbXineAasWm5ojXoN8xEwK5Kd3/TrhNn1wByuD52UxWRLy8pu+kRMniEi6Eq9Zg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "fdir": "^6.5.0",
        "picomatch": "^4.0.4"
      },
      "engines": {
        "node": ">=12.0.0"
      },
      "funding": {
        "url": "https://github.com/sponsors/SuperchupuDev"
      }
    },
    "node_modules/tmp": {
      "version": "0.0.33",
      "resolved": "https://registry.npmjs.org/tmp/-/tmp-0.0.33.tgz",
      "integrity": "sha512-jRCJlojKnZ3addtTOjdIqoRuPEKBvNXcGYqzO6zWZX8KfKEpnGY5jfggJQ3EjKuu8D4bJRr0y+cYJFmYbImXGw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "os-tmpdir": "~1.0.2"
      },
      "engines": {
        "node": ">=0.6.0"
      }
    },
    "node_modules/to-regex-range": {
      "version": "5.0.1",
      "resolved": "https://registry.npmjs.org/to-regex-range/-/to-regex-range-5.0.1.tgz",
      "integrity": "sha512-65P7iz6X5yEr1cwcgvQxbbIw7Uk3gOy5dIdtZ4rDveLqhrdJP+Li/Hx6tyK0NEb+2GCyneCMJiGqrADCSNk8sQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "is-number": "^7.0.0"
      },
      "engines": {
        "node": ">=8.0"
      }
    },
    "node_modules/toidentifier": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/toidentifier/-/toidentifier-1.0.1.tgz",
      "integrity": "sha512-o5sSPKEkg/DIQNmH43V0/uerLrpzVedkUh8tGNvaeXpfpuwjKenlSox/2O/BTlZUtEe+JG7s5YhEz608PlAHRA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.6"
      }
    },
    "node_modules/tslib": {
      "version": "2.7.0",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-2.7.0.tgz",
      "integrity": "sha512-gLXCKdN1/j47AiHiOkJN69hJmcbGTHI0ImLmbYLHykhgeN0jVGola9yVjFgzCUklsZQMW55o+dW7IXv3RCXDzA==",
      "license": "0BSD"
    },
    "node_modules/tsort": {
      "version": "0.0.1",
      "resolved": "https://registry.npmjs.org/tsort/-/tsort-0.0.1.tgz",
      "integrity": "sha512-Tyrf5mxF8Ofs1tNoxA13lFeZ2Zrbd6cKbuH3V+MQ5sb6DtBj5FjrXVsRWT8YvNAQTqNoz66dz1WsbigI22aEnw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/type-fest": {
      "version": "0.21.3",
      "resolved": "https://registry.npmjs.org/type-fest/-/type-fest-0.21.3.tgz",
      "integrity": "sha512-t0rzBq87m3fVcduHDUFhKmyyX+9eo6WQjZvf51Ea/M0Q7+T374Jp1aUiyUl0GKxp8M/OETVHSDvmkyPgvX+X2w==",
      "dev": true,
      "license": "(MIT OR CC0-1.0)",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/undici": {
      "version": "5.29.0",
      "resolved": "https://registry.npmjs.org/undici/-/undici-5.29.0.tgz",
      "integrity": "sha512-raqeBD6NQK4SkWhQzeYKd1KmIG6dllBOTt55Rmkt4HtI9mwdWtJljnrXjAFUBLTSN67HWrOIZ3EPF4kjUw80Bg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@fastify/busboy": "^2.0.0"
      },
      "engines": {
        "node": ">=14.0"
      }
    },
    "node_modules/undici-types": {
      "version": "6.19.8",
      "resolved": "https://registry.npmjs.org/undici-types/-/undici-types-6.19.8.tgz",
      "integrity": "sha512-ve2KP6f/JnbPBFyobGHuerC9g1FYGn/F8n1LWTwNxCEzd6IfqTwUQcNXgEtmmQ6DlRrC1hrSrBnCZPokRrDHjw==",
      "license": "MIT"
    },
    "node_modules/universalify": {
      "version": "0.1.2",
      "resolved": "https://registry.npmjs.org/universalify/-/universalify-0.1.2.tgz",
      "integrity": "sha512-rBJeI5CXAlmy1pV+617WB9J63U6XcazHHF2f2dbJix4XzpUF0RS3Zbj0FGIOCAva5P/d/GBOYaACQ1w+0azUkg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 4.0.0"
      }
    },
    "node_modules/unpipe": {
      "version": "1.0.0",
      "resolved": "https://registry.npmjs.org/unpipe/-/unpipe-1.0.0.tgz",
      "integrity": "sha512-pjy2bYhSsufwWlKwPc+l3cN7+wuJlK6uz0YdJEOlQDbl6jo/YlPi4mb8agUkVC8BF7V8NuzeyPNqRksA3hztKQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 0.8"
      }
    },
    "node_modules/util-deprecate": {
      "version": "1.0.2",
      "resolved": "https://registry.npmjs.org/util-deprecate/-/util-deprecate-1.0.2.tgz",
      "integrity": "sha512-EPD5q1uXyFxJpCrLnCc1nHnq3gOa6DZBocAIiI2TaSCA7VCJ1UJDMagCzIkXNsUYfD1daK//LTEQ8xiIbrHtcw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/uuid": {
      "version": "8.3.2",
      "resolved": "https://registry.npmjs.org/uuid/-/uuid-8.3.2.tgz",
      "integrity": "sha512-+NYs2QeMWy+GWFOEm9xnn6HCDp0l7QBD7ml8zLUmJ+93Q5NF0NocErnwkTkXVFNiX3/fpC6afS8Dhb/gz7R7eg==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "uuid": "dist/bin/uuid"
      }
    },
    "node_modules/widest-line": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/widest-line/-/widest-line-3.1.0.tgz",
      "integrity": "sha512-NsmoXalsWVDMGupxZ5R08ka9flZjjiLvHVAWYOKtiKM8ujtZWr9cRffak+uSE48+Ob8ObalXpwyeUiyDD6QFgg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "string-width": "^4.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/workerpool": {
      "version": "6.5.1",
      "resolved": "https://registry.npmjs.org/workerpool/-/workerpool-6.5.1.tgz",
      "integrity": "sha512-Fs4dNYcsdpYSAfVxhnl1L5zTksjvOJxtC5hzMNl+1t9B8hTJTdKDyZ5ju7ztgPy+ft9tBFXoOlDNiOT9WUXZlA==",
      "dev": true,
      "license": "Apache-2.0"
    },
    "node_modules/wrap-ansi": {
      "version": "7.0.0",
      "resolved": "https://registry.npmjs.org/wrap-ansi/-/wrap-ansi-7.0.0.tgz",
      "integrity": "sha512-YVGIj2kamLSTxw6NsZjoBxfSwsn0ycdesmc4p+Q21c5zPuZ1pl+NfxVdxPtdHvmNVOQ6XSYG4AUtyt/Fi7D16Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ansi-styles": "^4.0.0",
        "string-width": "^4.1.0",
        "strip-ansi": "^6.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/chalk/wrap-ansi?sponsor=1"
      }
    },
    "node_modules/wrappy": {
      "version": "1.0.2",
      "resolved": "https://registry.npmjs.org/wrappy/-/wrappy-1.0.2.tgz",
      "integrity": "sha512-l4Sp/DRseor9wL6EvV2+TuQn63dMkPjZ/sp9XkghTEbV9KlPS1xUsZ3u7/IQO4wxtcFB4bgpQPRcR3QCvezPcQ==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/ws": {
      "version": "7.5.10",
      "resolved": "https://registry.npmjs.org/ws/-/ws-7.5.10.tgz",
      "integrity": "sha512-+dbF1tHwZpXcbOJdVOkzLDxZP1ailvSxM6ZweXTegylPny803bFhA+vqBYw4s31NSAk4S2Qz+AKXK9a4wkdjcQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8.3.0"
      },
      "peerDependencies": {
        "bufferutil": "^4.0.1",
        "utf-8-validate": "^5.0.2"
      },
      "peerDependenciesMeta": {
        "bufferutil": {
          "optional": true
        },
        "utf-8-validate": {
          "optional": true
        }
      }
    },
    "node_modules/y18n": {
      "version": "5.0.8",
      "resolved": "https://registry.npmjs.org/y18n/-/y18n-5.0.8.tgz",
      "integrity": "sha512-0pfFzegeDWJHJIAmTLRP2DwHjdF5s7jo9tuztdQxAhINCdvS+3nGINqPd00AphqJR/0LhANUS6/+7SCb98YOfA==",
      "dev": true,
      "license": "ISC",
      "engines": {
        "node": ">=10"
      }
    },
    "node_modules/yargs": {
      "version": "16.2.0",
      "resolved": "https://registry.npmjs.org/yargs/-/yargs-16.2.0.tgz",
      "integrity": "sha512-D1mvvtDG0L5ft/jGWkLpG1+m0eQxOfaBvTNELraWj22wSVUMWxZUvYgJYcKh6jGGIkJFhH4IZPQhR4TKpc8mBw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "cliui": "^7.0.2",
        "escalade": "^3.1.1",
        "get-caller-file": "^2.0.5",
        "require-directory": "^2.1.1",
        "string-width": "^4.2.0",
        "y18n": "^5.0.5",
        "yargs-parser": "^20.2.2"
      },
      "engines": {
        "node": ">=10"
      }
    },
    "node_modules/yargs-parser": {
      "version": "20.2.9",
      "resolved": "https://registry.npmjs.org/yargs-parser/-/yargs-parser-20.2.9.tgz",
      "integrity": "sha512-y11nGElTIV+CT3Zv9t7VKl+Q3hTQoT9a1Qzezhhl6Rp21gJ/IVTW7Z3y9EWXhuUBC2Shnf+DX0antecpAwSP8w==",
      "dev": true,
      "license": "ISC",
      "engines": {
        "node": ">=10"
      }
    },
    "node_modules/yargs-unparser": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/yargs-unparser/-/yargs-unparser-2.0.0.tgz",
      "integrity": "sha512-7pRTIA9Qc1caZ0bZ6RYRGbHJthJWuakf+WmHK0rVeLkNrrGhfoabBNdue6kdINI6r4if7ocq9aD/n7xwKOdzOA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "camelcase": "^6.0.0",
        "decamelize": "^4.0.0",
        "flat": "^5.0.2",
        "is-plain-obj": "^2.1.0"
      },
      "engines": {
        "node": ">=10"
      }
    },
    "node_modules/yocto-queue": {
      "version": "0.1.0",
      "resolved": "https://registry.npmjs.org/yocto-queue/-/yocto-queue-0.1.0.tgz",
      "integrity": "sha512-rVksvsnNCdJ/ohGc6xgPwyN8eheCxsiLM8mxuE/t/mOVqJewPuO1miLpTHQiRgTKCLexL4MeAFVagts7HmNZ2Q==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    }
  }
}





function playSong() {
    document.getElementById("audioPlayer").play();
}

async function buySong(id) {
    if (!signer) {
        alert("Connect wallet first");
        return;
    }

    const tx = await signer.sendTransaction({
        to: "0xYourContractAddressHere",
        value: ethers.parseEther("0.01")
    });

    console.log("TX:", tx.hash);
}





<!doctype html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" type="text/css" href="css/main.css">
        <script src="https://cdn.jsdelivr.net/npm/ethers@6.7.0/dist/ethers.umd.min.js" defer></script>

         <!-- JS FILE -->
         <script src="app.js" defer></script>
            <title>Blochchain | Smart_Music</title>
    </head> 
    
    <body>
        <header>
            <div id="Logo">
                <img src="img/blochchain-music-smart.jpeg">
                <h2>BlockChain | Music-Smart</h2>
            </div>
            <nav>
                <div class="nav-links">
                    <ul>
                        <li><a href="/index.html">Browse</a></li>
                        <li><a href="/analysis.html">Analysis</a></li>
                        <li><a href="/chatroom.html">Chatroom</a></li>
                        <!-- <li><a href="/registered_songs.html">Registered Songs</a></li> -->
                        <li><a href="/Profile.html">Profile</a></li>
                        <li><a href="/login.html">Login</a></li>
                        
                        <li><a href="/logout.html">Logout</a></li>
                    </ul>
                </div>
            </nav>
                <div>
                    <button id="connectBtn">Connect Wallet</button>
                         <p id="walletAddress"></p>
                </div>
        </header>
        <main class="page-center">
            <div class="logout-container">
                 <h2>You have been logged out</h2>
                 <form action="/login.html">
                     <button type="submit">Log In Again</button>
                 </form>
                 <p>Thank you for visiting.</p>
            </div>
        </main>
</body>
</html>




<!doctype html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" type="text/css" href="css/main.css">
        <script src="https://cdn.jsdelivr.net/npm/ethers@6.7.0/dist/ethers.umd.min.js" defer></script>

         <!-- JS FILE -->
         <script src="app.js" defer></script>
            <title>Blochchain | Smart_Music</title>
    </head> 
    
    <body>
        <header>
            <div id="Logo">
                <img src="img/blochchain-music-smart.jpeg">
               <h2>BlockChain | Music-Smart</h2>
            </div>
            <nav>
                <div class="nav-links">
                  <ul>
                    <li><a href="/index.html">Browse</a></li>
                    <li><a href="/analysis.html">Analysis</a></li>
                    <li><a href="/chatroom.html">Chatroom</a></li>
                    <!-- <li><a href="/registered_songs.html">Registered Songs</a></li> -->
                    <li><a href="/Profile.html">Profile</a></li>
                    <li><a href="/login.html">Login</a></li>
                        
                    <li><a href="/logout.html">Logout</a></li>
                  </ul>
                </div>
            </nav>
                <div>
                     <button id="connectBtn">Connect Wallet</button>
                         <p id="walletAddress"></p>
                </div>
        </header>
        <main class="page-center">
          <div class="login-container">
            <div class="auth-toggle">
              <button id="showLoginBtn" class="active" type="button">Login</button>
              <button id="showRegisterBtn" type="button">Register</button>
            </div>
            <div class="auth-grid">
              <div class="auth-card login-card active">
                <h2>Login</h2>
                <form action="index.html">
                  <input type="text" placeholder="Username" required />
                  <input type="password" placeholder="Password" required />
                  <button type="submit">Login</button>
                </form>
              </div>
              <div class="auth-card register-card">
                <h2>Register</h2>
                <form action="index.html">
                  <input type="text" placeholder="Full Name" required />
                  <input type="email" placeholder="Email" required />
                  <input type="password" placeholder="Password" required />
                  <button type="submit">Register</button>
                </form>
              </div>
            </div>
            <p>Welcome back! Use your wallet and account to access your music.</p>
          </div>
        </main>
        <script>
          document.addEventListener('DOMContentLoaded', function () {
            const loginBtn = document.getElementById('showLoginBtn');
            const registerBtn = document.getElementById('showRegisterBtn');
            const loginCard = document.querySelector('.login-card');
            const registerCard = document.querySelector('.register-card');

            function toggleAuth(showLogin) {
              loginBtn.classList.toggle('active', showLogin);
              registerBtn.classList.toggle('active', !showLogin);
              loginCard.classList.toggle('active', showLogin);
              registerCard.classList.toggle('active', !showLogin);
            }

            loginBtn.addEventListener('click', function () {
              toggleAuth(true);
            });

            registerBtn.addEventListener('click', function () {
              toggleAuth(false);
            });
          });
        </script>
</body>
</html>




<!doctype html>
    <html lang="en">
    <head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Web3 Music App: browse, play, buy, and download music with blockchain integration.">
    <link rel="stylesheet" type="text/css" href="css/main.css">
    <script src="https://cdn.jsdelivr.net/npm/ethers@6.7.0/dist/ethers.umd.min.js" defer></script>
    <script src="app.js" defer></script>
    <title>Blochchain | Smart_Music | Live Chatroom</title>
    </head> 

    <body>
        <header>
            <div id="Logo">
                <img src="img/blochchain-music-smart.jpeg">
                <h2>BlockChain | Music-Smart</h2>
            </div>
            <nav>
                <div id="nav">
                    <ul>
                        <li><a href="/index.html">Browse</a></li>
                        <li><a href="/analysis.html">Analysis</a></li>
                        <li><a href="/chatroom.html">Chatroom</a></li>
                        <li><a href="/Profile.html">Profile</a></li>
                        <li><a href="/login.html">Login</a></li>
                        <li><a href="/logout.html">Logout</a></li>
                    </ul>
                    
                </div>
            </nav>
                <div>
                    <button id="connectBtn">Connect Wallet</button>
                         <p id="walletAddress"></p>
                </div>
        </header>
     
        <section id="banner">
            <div id="br">
                <h3>Your Solution is here!!!</h3>
                <H4>Blockchain | SmartMusic Platform, is your place to be.</H4>
                <p>Step into the future of music with our blockchain-powered application.
                    <br> Discover a seamless platform where artists and fans connect directly,
                </br> ensuring fair payments, transparent royalties, and secure digital ownership.
                <br> Stream, buy, and invest in music using cutting-edge technology, while enjoying
            </br> fast transactions and real-time revenue sharing. Built with smart contracts and decentralized storage,
            <br> this app redefines how music is created, distributed, and monetized in the digital age, empowering creators </br>
             and delivering true value to every listener worldwide.
                </p>
            </div>
            <div id="bpic">
                <img src="img/music-imagery-dark-colour.jpg">
            </div>
        </section>

        <section class="search-section">
            <div style="display: flex; flex-direction: column; align-items: center; justify-content: center;">
                <h2 style="text-align: center; margin-bottom: 12px;">Spotify Song Search</h2>
                <div class="search-container" style="display: flex; gap: 8px; justify-content: center; align-items: center;">
                    <input type="text" id="spotifySearch" placeholder="Search for songs...">
                    <button onclick="searchSpotify()">Search</button>
                    <button id="initSpotifyBtn" type="button">Initialize Spotify</button>
                </div>
                <p id="spotifyStatus" class="spotify-status" style="text-align: center;">Spotify status: not initialized</p>
            </div>
            <div id="searchResults"></div>
        </section>

        <section class="spotify-artist-section">
            <h2>Spotify Artist Content</h2>
            <div class="search-container">
                <input type="text" id="spotifyArtistQuery" placeholder="Spotify artist name or ID">
                <button id="connectSpotifyArtistBtn">Search Artist</button>
            </div>
            <div id="artistLibrary"></div>
        </section>

        <section class="spotify-section">
        <h2>Listen & Invest in This Track</h2>

        <div class="spotify-container">
            <iframe 
            class="spotify-iframe"
            title="Spotify track embed"
            src="https://open.spotify.com/embed/track/11dFghVXANMlKmJXsNCbNl" 
            width="300" 
            height="380" 
            frameborder="0"
            allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">
            </iframe>
        </div>

        <div class="invest-section">
            <p>Support the artist in different ways:</p>
            <button onclick="buyDownloadRights(1)">
             Buy Download Rights 🎵 (0.01 AVAX)
            </button>

            <button onclick="investInSong(1, 100)">
             Invest in Song 💰 (100 tokens for 100 AVAX)
            </button>

            <button onclick="buyFullRights(1)">
             Buy Full Rights 👑 (1000 AVAX)
            </button>

            <p id="status"></p>
        </div>
        
     </section>

        
        <section id="contact">
          <aside class="sidebar">
        <h2>Library</h2>
        <ul>
            <li>🎵 Songs</li>
            <li>📀 Albums</li>
            <li>🎤 Artists</li>
            <li>📁 Playlists</li>
        </ul>
    </aside>
        </section>

<section>
        <h1>My Music Library 🎧</h1>
        <div class="library-controls">
            <button id="loadLibraryBtn">Load My Songs</button>
            <button id="loadArtistsBtn">View Artists</button>
            <button id="loadInvestmentsBtn">View Investments</button>
            <button type="button" onclick="document.getElementById('downloadedSongsSection').scrollIntoView({ behavior: 'smooth' });">Downloaded Songs</button>
            <button type="button" onclick="document.getElementById('downloadedAlbumsSection').scrollIntoView({ behavior: 'smooth' });">Downloaded Albums</button>
        </div>
        <div id="library"></div>
        <div id="investmentSection">
            <h2>My Investments</h2>
            <div id="investmentList"></div>
        </div>
        <div class="downloaded-songs" id="downloadedSongsSection">
            <h2>Downloaded Songs</h2>
            <div class="card">
                <h3>Downloaded Track 1</h3>
                <p>Artist A</p>
                <button>▶ Play</button>
                <button onclick="downloadItem('Downloaded Track 1', 'song')">📥 Download</button>
            </div>
            <div class="card">
                <h3>Downloaded Track 2</h3>
                <p>Artist B</p>
                <button>▶ Play</button>
                <button onclick="downloadItem('Downloaded Track 2', 'song')">📥 Download</button>
            </div>
        </div>
        <div class="downloaded-albums" id="downloadedAlbumsSection">
            <h2>Downloaded Albums</h2>
            <div class="card">
                <h3>Album One</h3>
                <p>Artist A</p>
                <button onclick="playAlbum('Album One')">▶ Play Album</button>
                <button onclick="downloadItem('Album One', 'album')">📥 Download Album</button>
            </div>
            <div class="card">
                <h3>Album Two</h3>
                <p>Artist B</p>
                <button onclick="playAlbum('Album Two')">▶ Play Album</button>
                <button onclick="downloadItem('Album Two', 'album')">📥 Download Album</button>
            </div>
        </div>
        <div class="playlist-creator">
            <h2>Create Your Download Playlist</h2>
            <input type="text" id="profilePlaylistName" placeholder="Playlist name" />
            <button type="button" onclick="createDownloadPlaylist('profilePlaylistName', 'profilePlaylistOutput')">Create Playlist</button>
            <div id="profilePlaylistOutput"></div>
        </div>
        </section>


<Footer>
    <div class="footer1">
        <img src="img/blochchain-music-smart.jpeg">
        <h2>davionlg@yahoo.co.uk</h2>
        <p> ** Cricklewood Broadway <br>london NW** *JG <br> Contact No: 07964815118</p>
        <p>copyright &#169; 2026 all right reserve | Singer/ Davion Gowie</p>
     </div>
     <div id="Lsocial">
            <a href="https://www.facebook.com/profile.php?id=100010061956882"><img src="img/fb.png"></a>
            <a href="https://www.instagram.com/dsignaturemillionmiles/"><img src="img/Instagram-logo.png"></a>
            <a href="https://www.linkedin.com/in/davion-gowie-ba614710a/"><img src="img/linkedin-logo.png"></a>
     </div>
</Footer>
    </body>
</html>




require("@nomicfoundation/hardhat-toolbox");

/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
  solidity: "0.8.20",
  networks: {
    avalanche: {
      url: "https://api.avax.network/ext/bc/C/rpc",
      accounts: [] // Add your private key here for deployment
    },
    fuji: {
      url: "https://api.avax-test.network/ext/bc/C/rpc",
      accounts: [] // Add your private key here for deployment

    }
  }
};




const chatMessages = document.getElementById('chatMessages');
const chatForm = document.getElementById('chatForm');
const usernameInput = document.getElementById('username');
const messageInput = document.getElementById('messageInput');

// Simple in-memory chat (replace with backend/socket for real-time)
let messages = [];

function renderMessages() {
    chatMessages.innerHTML = '';
    messages.forEach(msg => {
        const div = document.createElement('div');
        div.className = 'message';
        div.innerHTML = `<span class="user">${msg.user}</span><span class="time">${msg.time}</span>: ${msg.text}`;
        chatMessages.appendChild(div);
    });
    chatMessages.scrollTop = chatMessages.scrollHeight;
}

chatForm.addEventListener('submit', function(e) {
    e.preventDefault();
    const user = usernameInput.value.trim();
    const text = messageInput.value.trim();
    if (!user || !text) return;
    const now = new Date();
    const time = now.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
    messages.push({ user, text, time });
    renderMessages();
    messageInput.value = '';
});

// Optionally, poll or use websockets for real-time updates
renderMessages();




<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Web3 Music App: browse, play, buy, and download music with blockchain integration.">
    <link rel="stylesheet" type="text/css" href="css/main.css">
    <script src="https://cdn.jsdelivr.net/npm/ethers@6.7.0/dist/ethers.umd.min.js" defer></script>
    <!-- JS FILE -->
    <script src="app.js" defer></script>
    <title>Blochchain | Smart_Music | Live Chatroom</title>
    <style>
        .chat-container { max-width: 600px; margin: 40px auto; border: 1px solid #ccc; border-radius: 8px; background: #fff; }
        .chat-header { background: #222; color: #fff; padding: 16px; border-radius: 8px 8px 0 0; text-align: center; }
        .chat-messages { height: 350px; overflow-y: auto; padding: 16px; background: #f9f9f9; }
        .chat-input { display: flex; border-top: 1px solid #eee; }
        .chat-input input { flex: 1; padding: 12px; border: none; border-radius: 0 0 0 8px; }
        .chat-input button { padding: 12px 24px; border: none; background: #222; color: #fff; border-radius: 0 0 8px 0; cursor: pointer; }
        .message { margin-bottom: 12px; }
        .message .user { font-weight: bold; }
        .message .time { color: #888; font-size: 0.85em; margin-left: 8px; }
    </style>
</head>
<body>
    <header>
        <div id="Logo">
            <img src="img/blochchain-music-smart.jpeg">
            <h2>BlockChain | Music-Smart</h2>
        </div>
        <nav>
            <div id="nav">
                    <ul>
                        <li><a href="/index.html">Browse</a></li>
                        <li><a href="/analysis.html">Analysis</a></li>
                        <li><a href="/chatroom.html">Chatroom</a></li>
                        <li><a href="/Profile.html">Profile</a></li>
                        <li><a href="/login.html">Login</a></li>
                        <li><a href="/logout.html">Logout</a></li>
                    </ul>
            </div>
        </nav>
        <div>
            <button id="connectBtn">Connect Wallet</button>
            <p id="walletAddress"></p>
        </div>
    </header>

        <section id="banner">
            <div id="br">
                <h3>Welcome to the Live Chatroom!</h3>
                <h4>Connect, Share, and Grow Together</h4>
                <p>
                    This chatroom is a real-time space for artists, fans, and music lovers to connect and communicate.<br>
                    Discuss new releases, share feedback, ask questions, and network with the community.<br>
                    Whether you're looking for collaboration, support, or just want to talk music, this is your place.<br>
                    Join the conversation and help shape the future of music on the Blockchain SmartMusic Platform!
                </p>
            </div>
            <div id="bpic">
                <img src="img/music-imagery-dark-colour.jpg">
            </div>
        </section>

    <main>
        <div class="chat-container">
            <div class="chat-header">Live Chatroom (Artists & Fans)</div>
            <div class="chat-messages" id="chatMessages"></div>
            <form class="chat-input" id="chatForm">
                <select id="userRole" required style="max-width: 90px; margin-right: 6px;">
                    <option value="Artist">Artist</option>
                    <option value="Fan">Fan</option>
                </select>
                <input type="text" id="username" placeholder="Your name" required style="max-width: 120px;">
                <input type="text" id="messageInput" placeholder="Type your message..." required>
                <button type="submit">Send</button>
            </form>
        </div>
    </main>

    <footer>
        <div class="footer1">
            <img src="img/blochchain-music-smart.jpeg">
            <h2>davionlg@yahoo.co.uk</h2>
            <p> ** Cricklewood Broadway <br>london NW** *JG <br> Contact No: 07964815118</p>
            <p>copyright &#169; 2026 all right reserve | Singer/ Davion Gowie</p>
        </div>
        <div id="Lsocial">
            <a href="https://www.facebook.com/profile.php?id=100010061956882"><img src="img/fb-logo 011.png"></a>
            <a href="https://www.instagram.com/dsignaturemillionmiles/"><img src="img/Instagram logo.png"></a>
            <a href="https://www.linkedin.com/in/davion-gowie-ba614710a/"><img src="img/linkedin logo.png"></a>
        </div>
    </footer>
    <script src="chatroom.js"></script>
</body>
</html>




# === Link Spotify Artist Channel to Platform/User ===
@app.route('/artist/connect_spotify', methods=['POST'])
def connect_spotify_artist():
    data = request.get_json()
    artist_id = data.get('artist_id')
    artist_name = data.get('artist_name')
    wallet = data.get('wallet')
    if not (artist_id and artist_name and wallet):
        return jsonify({'success': False, 'error': 'Missing required fields.'}), 400
    # Store the mapping in MongoDB
    db['connected_artists'].update_one(
        {'artist_id': artist_id, 'wallet': wallet},
        {'$set': {'artist_name': artist_name, 'connected_at': time.time()}},
        upsert=True
    )
    return jsonify({'success': True, 'message': f"Artist '{artist_name}' connected to wallet {wallet}"})
# === Add Spotify Song to Marketplace ===
from web3 import Web3

# === Blockchain Investment and Download Endpoints ===
@app.route('/marketplace/invest', methods=['POST'])
def invest_in_song():
    data = request.get_json()
    song_id = data.get('song_id')
    token_amount = data.get('token_amount')
    wallet = data.get('wallet')
    if not (song_id and token_amount and wallet):
        return jsonify({'success': False, 'error': 'Missing required fields.'}), 400
    if not SMART_MUSIC_CONTRACT:
        return jsonify({'success': False, 'error': 'Smart contract not connected.'}), 500
    try:
        # 1 AVAX per token (customize as needed)
        value_wei = Web3.to_wei(float(token_amount), 'ether')
        tx = SMART_MUSIC_CONTRACT.functions.investInSong(int(song_id), int(token_amount)).build_transaction({
            'from': wallet,
            'nonce': w3.eth.get_transaction_count(wallet),
            'value': value_wei,
            'gas': 300000,
            'gasPrice': w3.eth.gas_price
        })
        return jsonify({'success': True, 'tx': tx})
    except Exception as e:
        return jsonify({'success': False, 'error': str(e)}), 500

@app.route('/marketplace/buy_download', methods=['POST'])
def buy_download_rights():
    data = request.get_json()
    song_id = data.get('song_id')
    wallet = data.get('wallet')
    if not (song_id and wallet):
        return jsonify({'success': False, 'error': 'Missing required fields.'}), 400
    if not SMART_MUSIC_CONTRACT:
        return jsonify({'success': False, 'error': 'Smart contract not connected.'}), 500
    try:
        song = SMART_MUSIC_CONTRACT.functions.getSong(int(song_id)).call()
        download_price_wei = song[5]
        tx = SMART_MUSIC_CONTRACT.functions.buyDownloadRights(int(song_id)).build_transaction({
            'from': wallet,
            'nonce': w3.eth.get_transaction_count(wallet),
            'value': download_price_wei,
            'gas': 200000,
            'gasPrice': w3.eth.gas_price
        })
        return jsonify({'success': True, 'tx': tx})
    except Exception as e:
        return jsonify({'success': False, 'error': str(e)}), 500

@app.route('/marketplace/buy_rights', methods=['POST'])
def buy_full_rights():
    data = request.get_json()
    song_id = data.get('song_id')
    wallet = data.get('wallet')
    if not (song_id and wallet):
        return jsonify({'success': False, 'error': 'Missing required fields.'}), 400
    if not SMART_MUSIC_CONTRACT:
        return jsonify({'success': False, 'error': 'Smart contract not connected.'}), 500
    try:
        song = SMART_MUSIC_CONTRACT.functions.getSong(int(song_id)).call()
        full_rights_price_wei = song[6]
        tx = SMART_MUSIC_CONTRACT.functions.buyFullRights(int(song_id)).build_transaction({
            'from': wallet,
            'nonce': w3.eth.get_transaction_count(wallet),
            'value': full_rights_price_wei,
            'gas': 200000,
            'gasPrice': w3.eth.gas_price
        })
        return jsonify({'success': True, 'tx': tx})
    except Exception as e:
        return jsonify({'success': False, 'error': str(e)}), 500

@app.route('/marketplace/add_spotify_song', methods=['POST'])
def add_spotify_song():
    data = request.get_json()
    title = data.get('title')
    artist = data.get('artist')
    spotify_id = data.get('spotify_id')
    download_price = data.get('download_price', 0.01)  # Default 0.01 AVAX
    full_rights_price = data.get('full_rights_price', 1000)  # Default 1000 AVAX
    wallet = data.get('wallet')

    if not (title and artist and spotify_id and wallet):
        return jsonify({'success': False, 'error': 'Missing required fields.'}), 400

    if not SMART_MUSIC_CONTRACT:
        return jsonify({'success': False, 'error': 'Smart contract not connected.'}), 500

    try:
        # Convert AVAX to Wei
        download_price_wei = Web3.to_wei(download_price, 'ether')
        full_rights_price_wei = Web3.to_wei(full_rights_price, 'ether')

        # Prepare transaction
        tx = SMART_MUSIC_CONTRACT.functions.addSongFromSpotify(
            title, artist, spotify_id, download_price_wei, full_rights_price_wei
        ).build_transaction({
            'from': wallet,
            'nonce': w3.eth.get_transaction_count(wallet),
            'gas': 300000,
            'gasPrice': w3.eth.gas_price
        })
        # NOTE: You must sign and send the transaction from the frontend or a secure backend wallet
        # Here we just return the tx data for signing
        return jsonify({'success': True, 'tx': tx})
    except Exception as e:
        return jsonify({'success': False, 'error': str(e)}), 500
from flask import Flask, request, jsonify
from flask_cors import CORS
import requests
import os
import ipfshttpclient
IPFS_API = os.getenv('IPFS_API', '/dns/localhost/tcp/5001/http')
try:
    ipfs_client = ipfshttpclient.connect(IPFS_API)
    print('Connected to IPFS node:', IPFS_API)
except Exception as e:
    ipfs_client = None
    print('Failed to connect to IPFS:', e)

# Utility: Upload file to IPFS
def upload_file_to_ipfs(filepath):
    if not ipfs_client:
        raise Exception('IPFS client not available')
    res = ipfs_client.add(filepath)
    return res['Hash']

# Utility: Upload metadata (dict) to IPFS
def upload_json_to_ipfs(data):
    if not ipfs_client:
        raise Exception('IPFS client not available')
    import json
    res = ipfs_client.add_json(data)
    return res
import time
import secrets
from web3 import Web3
from pymongo import MongoClient
from dotenv import load_dotenv

load_dotenv()

app = Flask(__name__)
CORS(app)

# MongoDB connection
MONGO_URI = os.getenv('MONGO_URI', 'mongodb://localhost:27017/')
client = MongoClient(MONGO_URI)
db = client['music_app']

# Collections
admin_contacts_collection = db['admin_contacts']
songs_collection = db['songs']
purchase_history_collection = db['purchase_history']
registered_songs_collection = db['registered_songs']
admin_sessions_collection = db['admin_sessions']

# =========================
# ADMIN CONTACT FORM ENDPOINT
@app.route('/admin/contact', methods=['POST'])
def admin_contact():
    data = request.get_json()
    name = data.get('name', '').strip()
    email = data.get('email', '').strip()
    message = data.get('message', '').strip()
    if not name or not email or not message:
        return jsonify({'success': False, 'error': 'All fields are required.'}), 400
    admin_contacts_collection.insert_one({
        'name': name,
        'email': email,
        'message': message,
        'timestamp': time.time()
    })
    return jsonify({'success': True, 'message': 'Your message has been sent to the admin.'})
# ADMIN AUTH
# Simple session token auth for admin dashboard access.
ADMIN_USERNAME = os.getenv('ADMIN_USERNAME', 'admin')
ADMIN_PASSWORD = os.getenv('ADMIN_PASSWORD', 'password')
SESSION_EXPIRY_SECONDS = 3600


def get_admin_token_from_request():
    auth_header = request.headers.get('Authorization', '')
    if auth_header.startswith('Bearer '):
        return auth_header.split(' ', 1)[1].strip()
    return request.args.get('admin_token')


def validate_admin_token(token):
    if not token:
        return False
    session = admin_sessions_collection.find_one({'token': token})
    if not session:
        return False
    if session['expires_at'] < time.time():
        admin_sessions_collection.delete_one({'token': token})
        return False
    return True

# =========================
# SPOTIFY CONFIGURATION
# =========================
# To get Spotify API credentials:
# 1. Go to https://developer.spotify.com/dashboard
# 2. Create an app
# 3. Copy Client ID and Client Secret
# 4. Set environment variables or edit the lines below

SPOTIFY_CLIENT_ID = os.getenv('SPOTIFY_CLIENT_ID', 'your_client_id_here')
SPOTIFY_CLIENT_SECRET = os.getenv('SPOTIFY_CLIENT_SECRET', 'your_client_secret_here')

# For testing without real credentials, set USE_MOCK_DATA = True
# When you have real Spotify API credentials, set USE_MOCK_DATA = False
# and set the environment variables:
# export SPOTIFY_CLIENT_ID="your_actual_client_id"
# export SPOTIFY_CLIENT_SECRET="your_actual_client_secret"
USE_MOCK_DATA = True

SPOTIFY_ACCESS_TOKEN = None

def get_spotify_token():
    global SPOTIFY_ACCESS_TOKEN
    if SPOTIFY_ACCESS_TOKEN:
        return SPOTIFY_ACCESS_TOKEN

    auth = requests.post('https://accounts.spotify.com/api/token', {
        'grant_type': 'client_credentials',
        'client_id': SPOTIFY_CLIENT_ID,
        'client_secret': SPOTIFY_CLIENT_SECRET,
    })

    if auth.status_code == 200:
        SPOTIFY_ACCESS_TOKEN = auth.json()['access_token']
        return SPOTIFY_ACCESS_TOKEN
    return None

# =========================
# AVALANCHE CONNECTION
# =========================
RPC = "https://api.avax.network/ext/bc/C/rpc"
w3 = Web3(Web3.HTTPProvider(RPC))

print("Blockchain connected:", w3.is_connected())

SMART_MUSIC_ADDRESS = os.getenv('SMART_MUSIC_ADDRESS', '').strip()
SMART_MUSIC_CONTRACT = None

SMART_MUSIC_ABI = [
    {
        "inputs": [{"internalType": "uint256", "name": "_songId", "type": "uint256"}],
        "name": "getSong",
        "outputs": [
            {"internalType": "uint256", "name": "id", "type": "uint256"},
            {"internalType": "string", "name": "title", "type": "string"},
            {"internalType": "string", "name": "artist", "type": "string"},
            {"internalType": "string", "name": "spotifyId", "type": "string"},
            {"internalType": "address", "name": "owner", "type": "address"},
            {"internalType": "uint256", "name": "downloadPrice", "type": "uint256"},
            {"internalType": "uint256", "name": "fullRightsPrice", "type": "uint256"},
            {"internalType": "address", "name": "investmentToken", "type": "address"},
            {"internalType": "bool", "name": "exists", "type": "bool"}
        ],
        "stateMutability": "view",
        "type": "function"
    },
    {
        "inputs": [],
        "name": "nextSongId",
        "outputs": [{"internalType": "uint256", "name": "", "type": "uint256"}],
        "stateMutability": "view",
        "type": "function"
    }
]

if SMART_MUSIC_ADDRESS.startswith('0x') and len(SMART_MUSIC_ADDRESS) == 42 and w3.is_connected():
    try:
        SMART_MUSIC_CONTRACT = w3.eth.contract(address=SMART_MUSIC_ADDRESS, abi=SMART_MUSIC_ABI)
        print("SmartMusic contract loaded:", SMART_MUSIC_ADDRESS)
    except Exception as e:
        print("Failed to load SmartMusic contract:", e)


def from_wei(wei_value):
    try:
        return float(w3.from_wei(wei_value, "ether"))
    except Exception:
        return 0.0


def get_song_metadata(song_id):
    if not SMART_MUSIC_CONTRACT:
        return None
    try:
        song_id = int(song_id)
        song = SMART_MUSIC_CONTRACT.functions.get_history_length()(song_id).call()
        return {
            "id": song[0],
            "title": song[1],
            "artist": song[2],
            "spotifyId": song[3],
            "owner": song[4],
            "downloadPrice": song[5],
            "fullRightsPrice": song[6],
            "investmentToken": song[7],
            "exists": song[8]
        }
    except Exception as e:
        print(f"Error fetching song metadata for song {song_id}:", e)
        return None


def get_contract_songs():
    if not SMART_MUSIC_CONTRACT:
        return []
    try:
        next_id = SMART_MUSIC_CONTRACT.functions.nextSongId().call()
        songs = []
        for song_id in range(1, int(next_id)):
            metadata = get_song_metadata(song_id)
            if metadata and metadata.get('exists'):
                songs.append(metadata)
        return songs
    except Exception as e:
        print("Error loading contract song list:", e)
        return []

# =========================
# ANALYSIS DATA STORAGE
# =========================
# Now using MongoDB for persistent storage
streaming_data = {
    "Artist A": {"streams": 12500, "trend": 15, "top_track": "Song Alpha"},
    "Artist B": {"streams": 8300, "trend": -5, "top_track": "Song Beta"},
    "Davion Gowie": {"streams": 20000, "trend": 30, "top_track": "Song One"}
}

# =========================
# ANALYSIS ENDPOINTS
# =========================

@app.route("/analysis/sales", methods=["GET"])
def get_sales_analysis():
    """Get sales analysis data from purchase history and contract metadata"""
    purchases = list(purchase_history_collection.find())
    if not purchases:
        contract_songs = get_contract_songs()
        if contract_songs:
            top_song = contract_songs[0]
            return jsonify({
                "total_revenue": "0.00",
                "currency": "AVAX",
                "top_selling_song": {
                    "title": top_song["title"],
                    "revenue": "0.00"
                },
                "top_album": {
                    "title": "No sales yet",
                    "revenue": "0.00"
                },
                "recent_transactions": []
            })

        return jsonify({
            "total_revenue": "1.25",
            "currency": "AVAX",
            "top_selling_song": {
                "title": "Song One",
                "revenue": "0.50"
            },
            "top_album": {
                "title": "Fresh Album",
                "revenue": "0.75"
            },
            "recent_transactions": [
                {"item": "Song One", "amount": "0.01", "type": "download"},
                {"item": "New Hit Song", "amount": "0.01", "type": "download"},
                {"item": "Fresh Album", "amount": "0.03", "type": "download"}
            ]
        })

    total_revenue = 0.0
    song_sales = {}
    album_sales = {}
    recent_transactions = []

    for purchase in reversed(purchases[-10:]):
        amount = float(purchase.get("amount", purchase.get("price", 0)) or 0)
        total_revenue += amount

        item_name = purchase.get("song_title")
        if not item_name:
            metadata = get_song_metadata(purchase.get("song_id"))
            item_name = metadata["title"] if metadata else f"Song {purchase['song_id']}"

        purchase_type = purchase.get("type", "download")

        if purchase_type in ["download", "rights"]:
            song_sales[item_name] = song_sales.get(item_name, 0) + amount

        if "album" in item_name.lower():
            album_sales[item_name] = album_sales.get(item_name, 0) + amount

        recent_transactions.append({
            "item": item_name,
            "amount": f"{amount:.2f}",
            "type": purchase_type
        })

    top_song = max(song_sales.items(), key=lambda x: x[1]) if song_sales else ("Song One", 0.00)
    top_album = max(album_sales.items(), key=lambda x: x[1]) if album_sales else ("Fresh Album", 0.00)

    return jsonify({
        "total_revenue": f"{total_revenue:.2f}",
        "currency": "AVAX",
        "top_selling_song": {
            "title": top_song[0],
            "revenue": f"{top_song[1]:.2f}"
        },
        "top_album": {
            "title": top_album[0],
            "revenue": f"{top_album[1]:.2f}"
        },
        "recent_transactions": recent_transactions[:5]
    })

@app.route("/analysis/streaming", methods=["GET"])
def get_streaming_analysis():
    """Get streaming trends data based on contract songs and recent activity"""
    contract_songs = get_contract_songs()
    artist_stats = {}
    current_time = int(time.time())
    purchases = list(purchase_history_collection.find())

    if contract_songs:
        for song in contract_songs:
            artist = song.get("artist") or "Unknown Artist"
            artist_stats.setdefault(artist, {
                "streams": 2000,
                "trend": 5,
                "top_track": song.get("title", "Unknown")
            })

            song_purchases = [p for p in purchases if p.get("song_id") == song["id"]]
            purchase_score = len(song_purchases) * 2500
            artist_stats[artist]["streams"] += purchase_score

            if purchase_score > artist_stats[artist].get("streams", 0):
                artist_stats[artist]["top_track"] = song.get("title", artist_stats[artist]["top_track"])

        for artist, data in artist_stats.items():
            recent_activity = sum(1 for p in purchases if p.get("song_id") in [s["id"] for s in contract_songs if s.get("artist") == artist] and p.get("timestamp", 0) > current_time - 30 * 24 * 3600)
            data["trend"] = min(40, max(-10, recent_activity * 5))

        top_track = max(
            [(data["top_track"], data["streams"]) for data in artist_stats.values()],
            key=lambda x: x[1]
        ) if artist_stats else ("Song One", 0)

        return jsonify({
            "artists": [
                {
                    "name": artist,
                    "streams": stats["streams"],
                    "trend": stats["trend"],
                    "top_track": stats["top_track"]
                }
                for artist, stats in artist_stats.items()
            ],
            "top_performing_track": {
                "title": top_track[0],
                "streams": top_track[1]
            },
            "last_updated": current_time
        })

    import random
    
    for artist, data in streaming_data.items():
        variation = random.randint(-500, 500)
        data["streams"] += variation
        data["streams"] = max(0, data["streams"])
        data["trend"] = random.randint(-10, 40)

    top_track = max(
        [(artist_data["top_track"], artist_data["streams"]) for artist_data in streaming_data.values()],
        key=lambda x: x[1]
    )

    return jsonify({
        "artists": [
            {
                "name": artist,
                "streams": data["streams"],
                "trend": data["trend"],
                "top_track": data["top_track"]
            }
            for artist, data in streaming_data.items()
        ],
        "top_performing_track": {
            "title": top_track[0],
            "streams": top_track[1]
        },
        "last_updated": current_time
    })

    return jsonify({
        "artists": [
            {
                "name": artist,
                "streams": data["streams"],
                "trend": data["trend"],
                "top_track": data["top_track"]
            }
            for artist, data in streaming_data.items()
        ],
        "top_performing_track": {
            "title": top_track[0],
            "streams": top_track[1]
        },
        "last_updated": current_time
    })

@app.route("/analysis/artist/<artist_name>", methods=["GET"])
def get_artist_details(artist_name):
    """Get detailed analysis for a specific artist"""
    artist_name_lower = artist_name.lower()
    contract_songs = get_contract_songs()
    artist_songs = [song for song in contract_songs if song.get("artist", "").lower() == artist_name_lower]
    purchases = list(purchase_history_collection.find())

    if artist_songs:
        song_ids = [song["id"] for song in artist_songs]
        artist_purchases = [p for p in purchases if p.get("song_id") in song_ids]
        total_streams = sum(len([p for p in purchases if p.get("song_id") == song_id]) * 3000 + 1500 for song_id in song_ids)
        recent_songs = []
        for song in artist_songs:
            song_count = sum(1 for p in artist_purchases if p.get("song_id") == song["id"])
            recent_songs.append({
                "title": song["title"],
                "streams": song_count * 3000 + 1500
            })

        downloads = sum(1 for p in artist_purchases if p.get("type") == "download")
        investments = sum(float(p.get("amount", 0)) for p in artist_purchases if p.get("type") == "invest")
        monthly_trend = min(40, max(-10, sum(1 for p in artist_purchases if p.get("timestamp", 0) > time.time() - 30 * 24 * 3600) * 4))
        top_song = max(recent_songs, key=lambda s: s["streams"]) if recent_songs else {"title": artist_name, "streams": 0}

        return jsonify({
            "name": artist_name,
            "total_streams": total_streams,
            "monthly_trend": monthly_trend,
            "top_track": top_song["title"],
            "recent_songs": recent_songs,
            "revenue_breakdown": {
                "streaming": f"{total_streams * 0.003:.2f}",
                "downloads": f"{downloads * 0.01:.2f}",
                "investments": f"{investments:.2f}"
            }
        })

    if artist_name in streaming_data:
        artist_data = streaming_data[artist_name]
        return jsonify({
            "name": artist_name,
            "total_streams": artist_data["streams"],
            "monthly_trend": artist_data["trend"],
            "top_track": artist_data["top_track"],
            "recent_songs": [
                {"title": f"{artist_name} Hit 1", "streams": artist_data["streams"] // 3},
                {"title": f"{artist_name} Hit 2", "streams": artist_data["streams"] // 4},
                {"title": artist_data["top_track"], "streams": artist_data["streams"] // 2}
            ],
            "revenue_breakdown": {
                "streaming": f"{artist_data['streams'] * 0.003:.2f}",
                "downloads": "0.25",
                "investments": "0.50"
            }
        })

    return jsonify({"error": "Artist not found"}), 404

@app.route("/analysis/blockchain", methods=["GET"])
def get_blockchain_analysis():
    """Get blockchain-specific analytics"""
    purchases = list(purchase_history_collection.find())
    total_transactions = len(purchases)
    unique_buyers = len(set(purchase["wallet"] for purchase in purchases)) if purchases else 0

    # Calculate transaction types
    transaction_types = {}
    for purchase in purchases:
        tx_type = purchase.get("type", "download")
        transaction_types[tx_type] = transaction_types.get(tx_type, 0) + 1

    # Calculate average transaction value
    if purchases:
        total_value = sum(float(purchase.get("amount", purchase.get("price", 0))) for purchase in purchases)
        avg_transaction = total_value / total_transactions
    else:
        avg_transaction = 0.01

    return jsonify({
        "total_transactions": total_transactions,
        "unique_buyers": unique_buyers,
        "transaction_types": transaction_types,
        "average_transaction_value": f"{avg_transaction:.4f}",
        "currency": "AVAX",
        "network": "Avalanche",
        "gas_saved_vs_ethereum": "99%"  # Avalanche benefit
    })

# =========================
# RECORD PURCHASE (backend tracking)
# =========================
@app.route("/buy", methods=["POST"])
def buy_song():
    data = request.json

    song_id = data["song_id"]
    wallet = data["wallet"]
    tx_hash = data.get("tx_hash", "N/A")
    purchase_type = data.get("type", "download")  # download, invest, rights
    amount = data.get("amount", 0)

    metadata = get_song_metadata(song_id)
    song_title = metadata["title"] if metadata and metadata.get("exists") else f"Song {song_id}"

    if not amount:
        if purchase_type == "download" and metadata:
            amount = from_wei(metadata.get("downloadPrice", 0))
        elif purchase_type == "rights" and metadata:
            amount = from_wei(metadata.get("fullRightsPrice", 0))
        else:
            amount = float(data.get("amount", 0) or 0)

    try:
        amount = float(amount)
    except (TypeError, ValueError):
        amount = 0.0

    purchase_record = {
        "song_id": song_id,
        "song_title": song_title,
        "wallet": wallet,
        "tx_hash": tx_hash,
        "type": purchase_type,
        "amount": amount,
        "price": amount,
        "timestamp": int(time.time())
    }
    purchase_history_collection.insert_one(purchase_record)

    # Log different types of purchases
    if purchase_type == "download":
        print(f"Wallet {wallet} bought download rights for song {song_id}, Tx: {tx_hash}")
    elif purchase_type == "invest":
        print(f"Wallet {wallet} invested {amount} tokens in song {song_id}, Tx: {tx_hash}")
    elif purchase_type == "rights":
        print(f"Wallet {wallet} bought full rights for song {song_id}, Tx: {tx_hash}")

    return jsonify({
        "status": "success",
        "song_id": song_id,
        "wallet": wallet,
        "tx_hash": tx_hash,
        "type": purchase_type,
        "amount": amount
    })

# =========================
# SONG REGISTRATION
# =========================

@app.route("/song/register", methods=["POST"])
def register_song():
    data = request.get_json(force=True)

    title = data.get("songTitle")
    artists = data.get("artistNames", [])
    writers = data.get("writerNames", [])
    society = data.get("collectionSociety", "PRS")
    cae_ipi = data.get("caeIpi")
    isrc = data.get("isrc")
    publisher = data.get("publisher", "")
    ipfs_metadata_cid = None

    if not title or not cae_ipi or not isrc or not society:
        return jsonify({"status": "error", "message": "Missing required fields: song title, CAE/IPI, ISRC, and collection society."}), 400

    # Normalize values: accept strings or arrays
    if isinstance(artists, str):
        artists = [artists] if artists.strip() else []
    if isinstance(writers, str):
        writers = [writers] if writers.strip() else []

    registration_record = {
        "songTitle": title,
        "artistNames": artists,
        "writerNames": writers,
        "collectionSociety": society,
        "caeIpi": cae_ipi,
        "isrc": isrc,
        "publisher": publisher,
        "registered_at": int(time.time())
    }

    # Store metadata on IPFS
    try:
        ipfs_metadata_cid = upload_json_to_ipfs(registration_record)
        registration_record["ipfs_cid"] = ipfs_metadata_cid
    except Exception as e:
        print("IPFS upload failed:", e)
        registration_record["ipfs_cid"] = None

    registered_songs_collection.insert_one(registration_record)

    print(f"Registered song: {title}, Society={society}, CAE/IPI={cae_ipi}, ISRC={isrc}, IPFS CID={ipfs_metadata_cid}")

    return jsonify({
        "status": "success",
        "message": f"Song registered successfully with {society}.",
        "song": registration_record
    }), 201

@app.route("/admin/login", methods=["POST"])
def admin_login():
    data = request.get_json(force=True)
    username = data.get('username')
    password = data.get('password')

    if username != ADMIN_USERNAME or password != ADMIN_PASSWORD:
        return jsonify({"status": "error", "message": "Invalid admin credentials."}), 401

    token = secrets.token_urlsafe(32)
    admin_sessions_collection.insert_one({
        "token": token,
        "username": username,
        "expires_at": time.time() + SESSION_EXPIRY_SECONDS
    })

    return jsonify({
        "status": "success",
        "admin_token": token,
        "expires_in": SESSION_EXPIRY_SECONDS
    })


@app.route("/admin/logout", methods=["POST"])
def admin_logout():
    token = get_admin_token_from_request()
    admin_sessions_collection.delete_one({'token': token})
    return jsonify({"status": "success", "message": "Logged out."})


@app.route("/admin/validate", methods=["GET"])
def admin_validate():
    token = get_admin_token_from_request()
    if not validate_admin_token(token):
        return jsonify({"status": "error", "message": "Invalid admin token."}), 401
    session = admin_sessions_collection.find_one({'token': token})
    return jsonify({"status": "success", "username": session['username']})


@app.route("/song/registered", methods=["GET"])
def get_registered_songs():
    token = get_admin_token_from_request()
    if not validate_admin_token(token):
        return jsonify({"status": "error", "message": "Admin access required."}), 403

    return jsonify({
        "status": "success",
        "count": registered_songs_collection.count_documents({}),
        "songs": list(registered_songs_collection.find())
    })


@app.route("/spotify/search", methods=["GET"])
def search_spotify():
    query = request.args.get('q', '')
    if not query:
        return jsonify({"error": "Query parameter required"}), 400

    # Use mock data for testing
    if USE_MOCK_DATA:
        mock_tracks = [
            {
                'id': '4iV5W9uYEdYUVa79Axb7Rh',
                'title': 'Blinding Lights',
                'artist': 'The Weeknd',
                'album': 'After Hours',
                'preview_url': 'https://p.scdn.co/mp3-preview/example1',
                'external_url': 'https://open.spotify.com/track/4iV5W9uYEdYUVa79Axb7Rh'
            },
            {
                'id': '11dFghVXANMlKmJXsNCbNl',
                'title': 'Watermelon Sugar',
                'artist': 'Harry Styles',
                'album': 'Fine Line',
                'preview_url': 'https://p.scdn.co/mp3-preview/example2',
                'external_url': 'https://open.spotify.com/track/11dFghVXANMlKmJXsNCbNl'
            },
            {
                'id': '0VjIjW4GlUZAMYd2vXMi3b',
                'title': 'Levitating',
                'artist': 'Dua Lipa',
                'album': 'Future Nostalgia',
                'preview_url': 'https://p.scdn.co/mp3-preview/example3',
                'external_url': 'https://open.spotify.com/track/0VjIjW4GlUZAMYd2vXMi3b'
            }
        ]

        # Filter mock data based on query
        filtered_tracks = [
            track for track in mock_tracks
            if query.lower() in track['title'].lower() or query.lower() in track['artist'].lower()
        ]

        return jsonify(filtered_tracks[:10])

    # Real Spotify API call
    token = get_spotify_token()
    if not token:
        return jsonify({"error": "Failed to get Spotify access token"}), 500

    headers = {'Authorization': f'Bearer {token}'}
    response = requests.get(f'https://api.spotify.com/v1/search?q={query}&type=track&limit=10', headers=headers)

    if response.status_code == 200:
        data = response.json()
        tracks = []
        for item in data['tracks']['items']:
            tracks.append({
                'id': item['id'],
                'title': item['name'],
                'artist': item['artists'][0]['name'],
                'album': item['album']['name'],
                'preview_url': item['preview_url'],
                'external_url': item['external_urls']['spotify']
            })
        return jsonify(tracks)
    else:
        return jsonify({"error": "Failed to search Spotify"}), response.status_code

@app.route("/spotify/init", methods=["GET"])
def init_spotify():
    if USE_MOCK_DATA:
        return jsonify({"status": "mock", "message": "Spotify mock mode enabled"})

    token = get_spotify_token()
    if token:
        return jsonify({"status": "ok", "message": "Spotify token ready"})
    return jsonify({"status": "error", "message": "Unable to initialize Spotify"}), 500

@app.route("/spotify/artist", methods=["GET"])
def get_spotify_artist():
    query = request.args.get('artist', '')
    if not query:
        return jsonify({"error": "Artist query parameter required"}), 400

    if USE_MOCK_DATA:
        mock_artist_info = {
            'The Weeknd': {
                'id': '1Xyo4u8uXC1ZmMpatF05PJ',
                'name': 'The Weeknd',
                'tracks': [
                    {'name': 'Blinding Lights', 'album': {'name': 'After Hours'}, 'external_urls': {'spotify': 'https://open.spotify.com/track/4iV5W9uYEdYUVa79Axb7Rh'}},
                    {'name': 'Save Your Tears', 'album': {'name': 'After Hours'}, 'external_urls': {'spotify': 'https://open.spotify.com/track/4kQ0Y4xW7OsNxaGQDSNM2e'}}
                ],
                'albums': [
                    {'name': 'After Hours', 'external_urls': {'spotify': 'https://open.spotify.com/album/4yP0hdKOZPNshxUOjY0cZj'}}
                ],
                'playlists': [
                    {'name': 'The Weeknd Essentials', 'external_urls': {'spotify': 'https://open.spotify.com/playlist/37i9dQZF1DX2sUQwD7tbmL'}}
                ]
            },
            'Harry Styles': {
                'id': '6KImCVD70vtIoJWnq6nGn3',
                'name': 'Harry Styles',
                'tracks': [
                    {'name': 'Watermelon Sugar', 'album': {'name': 'Fine Line'}, 'external_urls': {'spotify': 'https://open.spotify.com/track/11dFghVXANMlKmJXsNCbNl'}},
                    {'name': 'Adore You', 'album': {'name': 'Fine Line'}, 'external_urls': {'spotify': 'https://open.spotify.com/track/6KImCVD70vtIoJWnq6nGn3'}}
                ],
                'albums': [
                    {'name': 'Fine Line', 'external_urls': {'spotify': 'https://open.spotify.com/album/4R1Cts5yU9G8a2yuK2Q4Ag'}}
                ],
                'playlists': [
                    {'name': 'Harry Styles Hits', 'external_urls': {'spotify': 'https://open.spotify.com/playlist/37i9dQZF1DX9x8uJtIy8Z1'}}
                ]
            }
        }

        artist_info = None
        for key, value in mock_artist_info.items():
            if query.lower() in key.lower() or query.lower() == value['id'].lower():
                artist_info = value
                break

        if not artist_info:
            return jsonify({
                'name': query,
                'tracks': [],
                'albums': [],
                'playlists': []
            })

        return jsonify(artist_info)

    token = get_spotify_token()
    if not token:
        return jsonify({"error": "Failed to get Spotify access token"}), 500

    headers = {'Authorization': f'Bearer {token}'}
    artist_search = requests.get(f'https://api.spotify.com/v1/search?q={query}&type=artist&limit=1', headers=headers)
    if artist_search.status_code != 200:
        return jsonify({"error": "Failed to search artist on Spotify"}), artist_search.status_code

    data = artist_search.json()
    artists = data.get('artists', {}).get('items', [])
    if not artists:
        return jsonify({"error": "Artist not found"}), 404

    artist = artists[0]
    artist_id = artist['id']
    artist_name = artist['name']

    top_tracks_resp = requests.get(f'https://api.spotify.com/v1/artists/{artist_id}/top-tracks?market=US', headers=headers)
    albums_resp = requests.get(f'https://api.spotify.com/v1/artists/{artist_id}/albums?include_groups=album,single&market=US&limit=5', headers=headers)

    if top_tracks_resp.status_code != 200 or albums_resp.status_code != 200:
        return jsonify({"error": "Failed to fetch artist details from Spotify"}), 500

    top_tracks = top_tracks_resp.json().get('tracks', [])
    albums = albums_resp.json().get('items', [])

    return jsonify({
        'id': artist_id,
        'name': artist_name,
        'tracks': [
            {
                'name': track['name'],
                'album': {'name': track['album']['name']},
                'external_urls': track['external_urls']
            }
            for track in top_tracks
        ],
        'albums': [
            {
                'name': album['name'],
                'external_urls': album['external_urls']
            }
            for album in albums
        ],
        'playlists': []
    })

@app.route("/spotify/track/<track_id>", methods=["GET"])
def get_spotify_track(track_id):
    # Use mock data for testing
    if USE_MOCK_DATA:
        mock_track_data = {
            '4iV5W9uYEdYUVa79Axb7Rh': {
                'id': '4iV5W9uYEdYUVa79Axb7Rh',
                'title': 'Blinding Lights',
                'artist': 'The Weeknd',
                'album': 'After Hours',
                'preview_url': 'https://p.scdn.co/mp3-preview/example1',
                'external_url': 'https://open.spotify.com/track/4iV5W9uYEdYUVa79Axb7Rh',
                'duration_ms': 200040,
                'popularity': 95
            },
            '11dFghVXANMlKmJXsNCbNl': {
                'id': '11dFghVXANMlKmJXsNCbNl',
                'title': 'Watermelon Sugar',
                'artist': 'Harry Styles',
                'album': 'Fine Line',
                'preview_url': 'https://p.scdn.co/mp3-preview/example2',
                'external_url': 'https://open.spotify.com/track/11dFghVXANMlKmJXsNCbNl',
                'duration_ms': 174000,
                'popularity': 88
            }
        }

        if track_id in mock_track_data:
            return jsonify(mock_track_data[track_id])
        else:
            return jsonify({"error": "Track not found"}), 404

    # Real Spotify API call
    token = get_spotify_token()
    if not token:
        return jsonify({"error": "Failed to get Spotify access token"}), 500

    headers = {'Authorization': f'Bearer {token}'}
    response = requests.get(f'https://api.spotify.com/v1/tracks/{track_id}', headers=headers)

    if response.status_code == 200:
        item = response.json()
        return jsonify({
            'id': item['id'],
            'title': item['name'],
            'artist': item['artists'][0]['name'],
            'album': item['album']['name'],
            'preview_url': item['preview_url'],
            'external_url': item['external_urls']['spotify'],
            'duration_ms': item['duration_ms'],
            'popularity': item['popularity']
        })
    else:
        return jsonify({"error": "Failed to get track"}), response.status_code

# =========================
# GET SONG LIST (for your HTML cards)
# =========================
@app.route("/songs", methods=["GET"])
def get_songs():
    return jsonify(get_contract_songs())

# =========================
# GET SINGLE SONG
# =========================
@app.route("/song/<int:song_id>")
def get_song(song_id):
    metadata = get_song_metadata(song_id)
    return jsonify(metadata if metadata else {})

# =========================
# USER LIBRARY
# =========================
@app.route("/library", methods=["GET"])
def get_library():
    wallet = request.args.get("wallet", None)
    library_items = []

    if wallet:
        purchases = list(purchase_history_collection.find({"wallet": {"$regex": f"^{wallet}$", "$options": "i"}}))
        for purchase in purchases:
            song_metadata = get_song_metadata(purchase.get("song_id"))
            library_items.append({
                "song_id": purchase["song_id"],
                "title": song_metadata["title"] if song_metadata and song_metadata.get("exists") else purchase.get("song_title", f"Song {purchase['song_id']}"),
                "artist": song_metadata["artist"] if song_metadata and song_metadata.get("exists") else purchase.get("artist", "Unknown Artist"),
                "album": purchase.get("album", "Unknown Album"),
                "type": purchase.get("type", "download"),
                "amount": purchase.get("amount", purchase.get("price", 0)),
                "tx_hash": purchase.get("tx_hash", "N/A"),
                "timestamp": purchase.get("timestamp", 0)
            })

    if not library_items:
        library_items = [
            {
                "song_id": 1,
                "title": "Song One",
                "artist": "Davion Gowie",
                "album": "Fresh Album",
                "type": "download",
                "amount": "0.01",
                "tx_hash": "demo",
                "timestamp": 0,
                "status": "Preview"
            },
            {
                "song_id": 2,
                "title": "Song Two",
                "artist": "Harry Styles",
                "album": "Fine Line",
                "type": "rights",
                "amount": "0.03",
                "tx_hash": "demo",
                "timestamp": 0,
                "status": "Preview"
            }
        ]

    return jsonify(library_items)

# =========================
# CHECK WALLET BALANCE (READ ONLY)
# =========================
@app.route("/balance/<address>")
def balance(address):
    bal = w3.eth.get_balance(address)
    return jsonify({
        "address": address,
        "balance_AVAX": w3.from_wei(bal, "ether")
    })

# =========================
# RUN SERVER
# =========================
if __name__ == "__main__":
    app.run(debug=True)







// Admin Contact Form Submission
document.addEventListener('DOMContentLoaded', function () {
    // Enforce login on all pages except login.html
    const isLoginPage = window.location.pathname.endsWith('login.html');
    const isLogoutPage = window.location.pathname.endsWith('logout.html');
    if (!isLoginPage && !isLogoutPage) {
        if (!localStorage.getItem('isLoggedIn')) {
            window.location.href = 'login.html';
            return;
        }
    }

    // Admin Contact Form Submission
    const adminContactForm = document.getElementById('adminContactForm');
    if (adminContactForm) {
        adminContactForm.addEventListener('submit', async function (e) {
            e.preventDefault();
            const name = document.getElementById('adminName').value.trim();
            const email = document.getElementById('adminEmail').value.trim();
            const message = document.getElementById('adminMessage').value.trim();
            const status = document.getElementById('adminContactStatus');
            status.textContent = 'Sending...';
            try {
                const response = await fetch('http://127.0.0.1:5000/admin/contact', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ name, email, message })
                });
                const data = await response.json();
                if (response.ok && data.success) {
                    status.textContent = 'Message sent successfully!';
                    adminContactForm.reset();
                } else {
                    status.textContent = data.error || 'Failed to send message.';
                }
            } catch (err) {
                status.textContent = 'Failed to send message.';
            }
        });
    }

    // Login form logic (only on login.html)
    if (isLoginPage) {
        const loginForm = document.querySelector('.login-card form');
        if (loginForm) {
            loginForm.addEventListener('submit', function (e) {
                e.preventDefault();
                // You can add real authentication here
                localStorage.setItem('isLoggedIn', 'true');
                window.location.href = 'index.html';
            });
        }
        // Register form logic (optional, for demo)
        const registerForm = document.querySelector('.register-card form');
        if (registerForm) {
            registerForm.addEventListener('submit', function (e) {
                e.preventDefault();
                // You can add real registration here
                localStorage.setItem('isLoggedIn', 'true');
                window.location.href = 'index.html';
            });
        }
    }

    // Logout logic (only on logout.html)
    if (isLogoutPage) {
        localStorage.removeItem('isLoggedIn');
        localStorage.removeItem('userWallet');
        window.userWallet = undefined;
    }
});
// Wallet connection logic
let provider;
let signer;
let accounts = [];

async function connectWallet() {
    // Require login before wallet connect
    if (!localStorage.getItem('isLoggedIn')) {
        alert('You must log in before connecting your wallet.');
        window.location.href = 'login.html';
        return;
    }
    if (typeof window.ethereum !== 'undefined') {
        try {
            provider = new ethers.BrowserProvider(window.ethereum);
            await provider.send("eth_requestAccounts", []);
            signer = await provider.getSigner();
            accounts = await provider.listAccounts();

            const address = accounts[0].address;
            document.getElementById("walletAddress").innerText = `Connected: ${address.slice(0, 6)}...${address.slice(-4)}`;
            document.getElementById("connectBtn").innerText = "Connected";

            window.userWallet = address;
            localStorage.setItem('userWallet', address);
        } catch (error) {
            console.error("Error connecting wallet:", error);
            alert("Failed to connect wallet");
        }
    } else {
        alert("Please install MetaMask or another Web3 wallet");
    }
}

// Event listener for connect button
const connectBtn = document.getElementById("connectBtn");
if (connectBtn) {
    connectBtn.addEventListener("click", connectWallet);
    // On page load, if logged in and wallet previously connected, restore wallet address
    if (localStorage.getItem('isLoggedIn') && localStorage.getItem('userWallet')) {
        window.userWallet = localStorage.getItem('userWallet');
        document.getElementById("walletAddress").innerText = `Connected: ${window.userWallet.slice(0, 6)}...${window.userWallet.slice(-4)}`;
        document.getElementById("connectBtn").innerText = "Connected";
    }
}

// Spotify search functionality
async function initializeSpotify() {
    const statusEl = document.getElementById("spotifyStatus");
    statusEl.textContent = "Spotify status: initializing...";

    try {
        const response = await fetch(`http://127.0.0.1:5000/spotify/init`);
        const data = await response.json();
        if (response.ok) {
            statusEl.textContent = `Spotify status: ${data.status} - ${data.message}`;
        } else {
            statusEl.textContent = `Spotify status: error - ${data.message || 'Initialization failed'}`;
        }
    } catch (error) {
        console.error("Error initializing Spotify:", error);
        statusEl.textContent = "Spotify status: failed to initialize";
    }
}

async function searchSpotify() {
    const query = document.getElementById("spotifySearch").value;
    if (!query) {
        alert("Please enter a search term");
        return;
    }

    try {
        const response = await fetch(`http://127.0.0.1:5000/spotify/search?q=${encodeURIComponent(query)}`);
        const tracks = await response.json();

        displaySearchResults(tracks);
    } catch (error) {
        console.error("Error searching Spotify:", error);
        document.getElementById("searchResults").innerHTML = "Search failed";
    }
}

function displaySearchResults(tracks) {
    const container = document.getElementById("searchResults");
    if (!container) return;
    if (!tracks || tracks.length === 0) {
        container.innerHTML = '<p>No results found.</p>';
        return;
    }
    container.innerHTML = tracks.map(track => `
        <div class="track-result">
            <h3>${track.title || track.name}</h3>
            <p>Artist: ${track.artist}</p>
            <p>Album: ${track.album}</p>
            <a href="${track.external_url}" target="_blank">Listen on Spotify</a><br>
            <button onclick="addSpotifySongToBlockchain('${track.title}', '${track.artist}', '${track.id}')">Add to Blockchain</button>
        </div>
    `).join("");
}

// Add a Spotify song to the blockchain via contract
async function addSpotifySongToBlockchain(title, artist, spotifyId) {
    if (!window.userWallet) {
        alert("Please connect your wallet first");
        return;
    }
    // Prompt for prices
    const downloadPrice = prompt("Enter download price in AVAX (e.g. 0.01):", "0.01");
    const fullRightsPrice = prompt("Enter full rights price in AVAX (e.g. 1):", "1");
    if (!downloadPrice || !fullRightsPrice) {
        alert("Prices are required.");
        return;
    }
    try {
        // Convert AVAX to Wei
        const downloadPriceWei = ethers.parseEther(downloadPrice);
        const fullRightsPriceWei = ethers.parseEther(fullRightsPrice);
        const provider = new ethers.BrowserProvider(window.ethereum);
        const signer = await provider.getSigner();
        const contract = new ethers.Contract(CONTRACT_ADDRESS, CONTRACT_ABI, signer);
        const tx = await contract.addSongFromSpotify(title, artist, spotifyId, downloadPriceWei, fullRightsPriceWei);
        await tx.wait();
        alert(`Song added to blockchain! Tx: ${tx.hash}`);
    } catch (err) {
        alert("Failed to add song: " + err.message);
    }
}

async function addToBlockchain(spotifyId, title, artist) {
    // This would typically be done by the artist/admin, but for demo purposes
    alert(`Song "${title}" by ${artist} would be added to the blockchain marketplace`);
    // In a real implementation, this would call a backend endpoint to add the song
}

function formatTrackCard(item) {
    return `
        <div class="track-result">
            <h3>${item.title || item.name}</h3>
            ${item.description ? `<p>${item.description}</p>` : ''}
            ${item.artist ? `<p>Artist: ${item.artist}</p>` : ''}
            ${item.album ? `<p>Album: ${item.album}</p>` : ''}
            ${item.type ? `<p>Type: ${item.type}</p>` : ''}
            ${item.amount ? `<p>Amount: ${item.amount} AVAX</p>` : ''}
            ${item.status ? `<p>Status: ${item.status}</p>` : ''}
            ${item.tx_hash ? `<p>Tx: ${item.tx_hash}</p>` : ''}
            ${item.external_url ? `<a href="${item.external_url}" target="_blank">Listen on Spotify</a>` : ''}
        </div>
    `;
}

function displayItems(containerId, items, emptyMessage) {
    const container = document.getElementById(containerId);
    if (!container) return;
    if (!items || items.length === 0) {
        container.innerHTML = `<p>${emptyMessage}</p>`;
        return;
    }
    // Only render dynamic content, no demo/hardcoded content
    container.innerHTML = items.map(formatTrackCard).join("");
}

function downloadItem(name, type) {
    const status = document.getElementById('status');
    if (status) {
        status.innerText = `${type === 'album' ? 'Album' : 'Song'} "${name}" downloaded to your library.`;
    }
    alert(`${type === 'album' ? 'Album' : 'Song'} "${name}" download started.`);
}

function playAlbum(name) {
    const status = document.getElementById('status');
    if (status) {
        status.innerText = `Playing album "${name}" from your library.`;
    }
}

async function createDownloadPlaylist(nameInputId = 'playlistName', outputId = 'playlistOutput') {
    const name = document.getElementById(nameInputId)?.value.trim() || 'My Downloaded Playlist';
    const output = document.getElementById(outputId);

    if (!output) return;

    try {
        const wallet = window.userWallet || "";
        const url = wallet ? `http://127.0.0.1:5000/library?wallet=${encodeURIComponent(wallet)}` : "http://127.0.0.1:5000/library";
        const response = await fetch(url);
        const libraryItems = await response.json();

        if (!Array.isArray(libraryItems) || libraryItems.length === 0) {
            output.innerHTML = '<p>No downloaded songs or albums available to add.</p>';
            return;
        }

        // Only use dynamic downloaded items
        const downloadedItems = libraryItems.filter(item => item.type === 'download');

        if (downloadedItems.length === 0) {
            output.innerHTML = '<p>No downloaded songs or albums available to add.</p>';
            return;
        }

        const items = downloadedItems.map(item => item.title || item.name || 'Unknown Item');

        output.innerHTML = `
            <div class="card playlist-card">
                <h4>${name}</h4>
                <p>${items.join(', ')}</p>
                <p>Playlist created from your downloaded songs and albums.</p>
            </div>
        `;
    } catch (error) {
        console.error('Error creating playlist:', error);
        output.innerHTML = '<p>Failed to create playlist. Please try again.</p>';
    }
}

async function searchSpotifyArtist() {
    const query = document.getElementById("spotifyArtistSearch").value;
    if (!query) {
        alert("Enter an artist name or Spotify artist ID to connect.");
        return;
    }

    try {
        const response = await fetch(`http://127.0.0.1:5000/spotify/artist?artist=${encodeURIComponent(query)}`);
        const artistData = await response.json();
        const artistLibrary = document.getElementById('artistLibrary');
        if (!artistLibrary) return;

        if (artistData.error) {
            artistLibrary.innerHTML = `<p>${artistData.error}</p>`;
            return;
        }

        // Show artist info and connect button
        let artistInfoHtml = '';
        if (artistData.name || artistData.id) {
            artistInfoHtml = `
                <div class="artist-info">
                    <h3>${artistData.name || query}</h3>
                    ${artistData.external_url ? `<a href="${artistData.external_url}" target="_blank">View on Spotify</a><br>` : ''}
                    <button onclick="connectSpotifyChannel('${artistData.id || query}', '${artistData.name || query}')">Connect Channel</button>
                </div>
            `;
        }

        let tracksHtml = '';
        if (artistData.tracks && Array.isArray(artistData.tracks)) {
            tracksHtml = artistData.tracks.map(track => `
                <div class="track-result">
                    <h4>${track.name}</h4>
                    <a href="${track.external_url}" target="_blank">Listen on Spotify</a><br>
                    <button onclick="addSpotifySongToBlockchain('${track.name}', '${artistData.name || query}', '${track.id}')">Add to Blockchain</button>
                </div>
            `).join("");
        }

        artistLibrary.innerHTML = artistInfoHtml + tracksHtml;
        // Optionally, handle albums/playlists as well
// Connect Spotify channel to platform (calls backend)
async function connectSpotifyChannel(artistId, artistName) {
    if (!window.userWallet) {
        alert("Please connect your wallet first");
        return;
    }
    try {
        const response = await fetch('http://127.0.0.1:5000/artist/connect_spotify', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                artist_id: artistId,
                artist_name: artistName,
                wallet: window.userWallet
            })
        });
        const data = await response.json();
        if (response.ok && data.success) {
            alert(`Artist '${artistName}' connected to your platform!`);
        } else {
            alert(data.error || 'Failed to connect artist.');
        }
    } catch (err) {
        alert('Failed to connect artist: ' + err.message);
    }
}

        if (artistData.albums) {
            libraryItems.push(...artistData.albums.map(album => ({
                title: album.name,
                artist: artistData.name || query,
                album: album.name,
                external_url: album.external_urls?.spotify,
                type: 'Album'
            })));
        }

        if (artistData.playlists) {
            libraryItems.push(...artistData.playlists.map(playlist => ({
                title: playlist.name,
                artist: artistData.name || query,
                album: '',
                external_url: playlist.external_urls?.spotify,
                type: 'Playlist'
            })));
        }

        displayItems('artistLibrary', libraryItems, 'No Spotify artist content found.');
    } catch (error) {
        console.error('Error loading Spotify artist library:', error);
        displayItems('artistLibrary', [], 'Failed to load Spotify artist library.');
    }
}

async function loadLibrary() {
    const libraryContainer = document.getElementById("library");
    if (!libraryContainer) return;

    const wallet = window.userWallet || "";
    const url = wallet ? `http://127.0.0.1:5000/library?wallet=${encodeURIComponent(wallet)}` : "http://127.0.0.1:5000/library";

    try {
        const response = await fetch(url);
        const libraryItems = await response.json();
        displayItems('library', libraryItems, 'No songs found in your library yet.');
    } catch (error) {
        console.error("Error loading library:", error);
        displayItems('library', [], 'Failed to load library.');
    }
}

async function loadArtists() {
    const libraryContainer = document.getElementById("library");
    if (!libraryContainer) return;

    const wallet = window.userWallet || "";
    const url = wallet ? `http://127.0.0.1:5000/library?wallet=${encodeURIComponent(wallet)}` : "http://127.0.0.1:5000/library";

    try {
        const response = await fetch(url);
        const libraryItems = await response.json();

        if (!Array.isArray(libraryItems) || libraryItems.length === 0) {
            displayItems('library', [], 'No artists found in your library yet.');
            return;
        }

        // Extract unique artists
        const artists = {};
        libraryItems.forEach(item => {
            const artist = item.artist || 'Unknown Artist';
            if (!artists[artist]) {
                artists[artist] = { name: artist, count: 0, items: [] };
            }
            artists[artist].count++;
            artists[artist].items.push(item);
        });

        const artistCards = Object.values(artists).map(artist => ({
            title: artist.name,
            description: `${artist.count} item(s) in your library`,
            type: 'Artist',
            count: artist.count
        }));

        displayItems('library', artistCards, 'No artists found in your library yet.');
    } catch (error) {
        console.error("Error loading artists:", error);
        displayItems('library', [], 'Failed to load artists.');
    }
}

const loadLibraryBtn = document.getElementById("loadLibraryBtn");
if (loadLibraryBtn) {
    loadLibraryBtn.addEventListener("click", loadLibrary);
}

const loadArtistsBtn = document.getElementById("loadArtistsBtn");
if (loadArtistsBtn) {
    loadArtistsBtn.addEventListener("click", loadArtists);
}

const initSpotifyBtn = document.getElementById("initSpotifyBtn");
if (initSpotifyBtn) {
    initSpotifyBtn.addEventListener("click", initializeSpotify);
    initializeSpotify();
}

const connectSpotifyArtistBtn = document.getElementById("searchSpotifyArtistBtn");
if (connectSpotifyArtistBtn) {
    connectSpotifyArtistBtn.addEventListener("click", searchSpotifyArtist);
}
// Ensure file ends with a closing brace if needed (none required for top-level script)





// Analysis page functionality
document.addEventListener('DOMContentLoaded', function() {
    loadSalesAnalysis();
    loadStreamingAnalysis();
    loadBlockchainAnalysis();
});

async function loadSalesAnalysis() {
    try {
        const response = await fetch('http://127.0.0.1:5000/analysis/sales');
        const data = await response.json();

        // Update total revenue
        document.querySelector('#sales-analysis .card:nth-child(1) p').textContent =
            `💰 ${data.total_revenue} ${data.currency}`;

        // Update top selling song
        const topSongCard = document.querySelector('#sales-analysis .card:nth-child(2)');
        topSongCard.querySelector('p:nth-child(1)').textContent = `🎵 ${data.top_selling_song.title}`;
        topSongCard.querySelector('p:nth-child(2)').textContent = `Sales: ${data.top_selling_song.revenue} ${data.currency}`;

        // Update top album
        const topAlbumCard = document.querySelector('#sales-analysis .card:nth-child(3)');
        topAlbumCard.querySelector('p:nth-child(1)').textContent = `📀 ${data.top_album.title}`;
        topAlbumCard.querySelector('p:nth-child(2)').textContent = `Sales: ${data.top_album.revenue} ${data.currency}`;

        // Update recent transactions
        const transactionsList = document.querySelector('#sales-analysis .card:nth-child(4) ul');
        transactionsList.innerHTML = '';
        data.recent_transactions.forEach(tx => {
            const li = document.createElement('li');
            li.textContent = `${tx.item} - ${tx.amount} ${data.currency} (${tx.type})`;
            transactionsList.appendChild(li);
        });

    } catch (error) {
        console.error('Error loading sales analysis:', error);
    }
}

async function loadStreamingAnalysis() {
    try {
        const response = await fetch('http://127.0.0.1:5000/analysis/streaming');
        const data = await response.json();

        // Update artist cards
        const artistCards = document.querySelectorAll('#streaming-trends .card');
        data.artists.forEach((artist, index) => {
            if (artistCards[index]) {
                const card = artistCards[index];
                card.querySelector('h3').textContent = artist.name;
                card.querySelector('p:nth-child(2)').textContent = `🎧 Streams: ${artist.streams.toLocaleString()}`;

                const trendElement = card.querySelector('p:nth-child(3)');
                const trendSymbol = artist.trend >= 0 ? '🔥' : '📉';
                trendElement.textContent = `${trendSymbol} Trending: ${artist.trend >= 0 ? '+' : ''}${artist.trend}%`;
            }
        });

        // Update top performing track
        const topTrackCard = document.querySelector('#streaming-trends .card:last-child');
        if (topTrackCard) {
            topTrackCard.querySelector('p:nth-child(1)').textContent = `🎵 ${data.top_performing_track.title}`;
            topTrackCard.querySelector('p:nth-child(2)').textContent = `Streams: ${data.top_performing_track.streams.toLocaleString()}+`;
        }

    } catch (error) {
        console.error('Error loading streaming analysis:', error);
    }
}

async function loadBlockchainAnalysis() {
    try {
        const response = await fetch('http://127.0.0.1:5000/analysis/blockchain');
        const data = await response.json();

        // Create or update blockchain analysis section
        let blockchainSection = document.getElementById('blockchain-analysis');
        if (!blockchainSection) {
            blockchainSection = document.createElement('section');
            blockchainSection.id = 'blockchain-analysis';
            blockchainSection.innerHTML = `
                <h2>⛓️ Blockchain Analytics</h2>
                <div class="card">
                    <h3>Network Statistics</h3>
                    <p id="total-tx">Total Transactions: --</p>
                    <p id="unique-buyers">Unique Buyers: --</p>
                    <p id="avg-tx">Average Transaction: -- AVAX</p>
                </div>
                <div class="card">
                    <h3>Transaction Types</h3>
                    <div id="tx-types"></div>
                </div>
                <div class="card">
                    <h3>Network Benefits</h3>
                    <p id="gas-saved">Gas Savings vs Ethereum: --</p>
                    <p>⚡ Fast Transactions</p>
                    <p>🔒 Secure & Transparent</p>
                </div>
            `;
            document.querySelector('footer').before(blockchainSection);
        }

        // Update blockchain stats
        document.getElementById('total-tx').textContent = `Total Transactions: ${data.total_transactions}`;
        document.getElementById('unique-buyers').textContent = `Unique Buyers: ${data.unique_buyers}`;
        document.getElementById('avg-tx').textContent = `Average Transaction: ${data.average_transaction_value} ${data.currency}`;
        document.getElementById('gas-saved').textContent = `Gas Savings vs Ethereum: ${data.gas_saved_vs_ethereum}`;

        // Update transaction types
        const txTypesDiv = document.getElementById('tx-types');
        txTypesDiv.innerHTML = '';
        Object.entries(data.transaction_types).forEach(([type, count]) => {
            const p = document.createElement('p');
            p.textContent = `${type.charAt(0).toUpperCase() + type.slice(1)}: ${count}`;
            txTypesDiv.appendChild(p);
        });

    } catch (error) {
        console.error('Error loading blockchain analysis:', error);
    }
}

// Function to view artist details (called from buttons)
async function viewArtistDetails(artistName) {
    try {
        const response = await fetch(`http://127.0.0.1:5000/analysis/artist/${encodeURIComponent(artistName)}`);
        const data = await response.json();

        // Create modal or detailed view
        alert(`Artist: ${data.name}\nStreams: ${data.total_streams}\nTrend: ${data.monthly_trend}%\nTop Track: ${data.top_track}\nRevenue: ${data.revenue_breakdown.streaming} AVAX`);

    } catch (error) {
        console.error('Error loading artist details:', error);
    }
}

// Auto-refresh data every 30 seconds
setInterval(() => {
    loadSalesAnalysis();
    loadStreamingAnalysis();
    loadBlockchainAnalysis();
}, 30000);





<!doctype html>
    <html lang="en">
    <head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Web3 Music App: browse, play, buy, and download music with blockchain integration.">
    <link rel="stylesheet" type="text/css" href="css/main.css">
    <script src="https://cdn.jsdelivr.net/npm/ethers@6.7.0/dist/ethers.umd.min.js" defer></script>
    <script src="app.js" defer></script>
    <script src="analysis.js" defer></script>
    <title>Blochchain | Smart_Music | Live Chatroom</title>
    </head> 
    
    <body>
        <header>
            <div id="Logo">
                <img src="img/blochchain-music-smart.jpeg">
                <h2>BlockChain | Music-Smart</h2>
            </div>
            <nav>
                <div id="nav">
                    <ul>
                        <li><a href="/index.html">Browse</a></li>
                        <li><a href="/analysis.html">Analysis</a></li>
                        <li><a href="/chatroom.html">Chatroom</a></li>
                        <li><a href="/Profile.html">Profile</a></li>
                        <li><a href="/login.html">Login</a></li>
                        <li><a href="/logout.html">Logout</a></li>
                    </ul>
                    
                </div>
            </nav>
                <div>
                    <button id="connectBtn">Connect Wallet</button>
                         <p id="walletAddress"></p>
                </div>
        </header>
     <section id="banner">
            <div id="br">
                <h4>Your Web3 Music Experience Starts Here</h4>
                <p>Track your music success in real time with powerful insights. Monitor total revenue, top-selling songs, and album performance while viewing recent transactions on the blockchain.</p>
                <p>Explore streaming trends across artists, identify rising stars, and see what is trending. Gain transparency, make smarter decisions, and grow your music presence with data-driven analytics.</p>
            </div>
            <div id="bpic">
                <img src="img/music-imagery-dark-colour.jpg">
            </div>
    
        </section>

<section id="sales-analysis">
    <h2>📊 Sales Analysis</h2>

    <div class="card">
        <h3>Total Revenue</h3>
        <p>💰 1.25 ETH</p>
    </div>

    <div class="card">
        <h3>Top Selling Song</h3>
        <p>🎵 Song One</p>
        <p>Sales: 0.50 ETH</p>
    </div>

    <div class="card">
        <h3>Top Album</h3>
        <p>📀 Fresh Album</p>
        <p>Sales: 0.75 ETH</p>
    </div>

    <div class="card">
        <h3>Recent Transactions</h3>
        <ul>
            <li>Song One - 0.01 ETH</li>
            <li>New Hit Song - 0.01 ETH</li>
            <li>Fresh Album - 0.03 ETH</li>
        </ul>
    </div>
</section>


<section id="streaming-trends">
    <h2>📈 Streaming Trends per Artist</h2>

    <div class="card">
        <h3>Artist A</h3>
        <p>🎧 Streams: 12,500</p>
        <p>🔥 Trending: +15%</p>
        <button onclick="viewArtistDetails('Artist A')">View Details</button>
    </div>

    <div class="card">
        <h3>Artist B</h3>
        <p>🎧 Streams: 8,300</p>
        <p>📉 Trending: -5%</p>
        <button onclick="viewArtistDetails('Artist B')">View Details</button>
    </div>

    <div class="card">
        <h3>Davion Gowie</h3>
        <p>🎧 Streams: 20,000</p>
        <p>🚀 Trending: +30%</p>
        <button onclick="viewArtistDetails('Davion Gowie')">View Details</button>
    </div>

    <div class="card">
        <h3>Top Performing Track</h3>
        <p>🎵 Song One</p>
        <p>Streams: 10,000+</p>
    </div>
</section>

<footer>
    <div class="footer1">
        <img src="img/blochchain-music-smart.jpeg">
        <h2>davionlg@yahoo.co.uk</h2>
        <p> ** Cricklewood Broadway <br>london NW** *JG <br> Contact No: 07964815118</p>
        <p>copyright &#169; 2026 all right reserve | Singer/ Davion Gowie</p>
     </div>
     <div id="Lsocial">
            <a href="https://www.facebook.com/profile.php?id=100010061956882"><img src="img/FB.png"></a>
            <a href="https://www.instagram.com/dsignaturemillionmiles/"><img src="img/Instagram-logo.png"></a>
            <a href="https://www.linkedin.com/in/davion-gowie-ba614710a/"><img src="img/linkedin-logo.png"></a>
     </div>
</footer>
    </body>
</html>




<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Admin Panel | Music Smart</title>
    <link rel="stylesheet" type="text/css" href="css/main.css">
</head>
<body>
    <header>
        <div id="Logo">
            <img src="img/blochchain-music-smart.jpeg" alt="Music Smart Logo">
            <h2>Admin Panel</h2>
        </div>
    </header>

    <main class="page-center">
        <div class="login-container">
            <div class="lookup-action" style="margin-bottom: 20px; display: flex; justify-content: space-between; gap: 12px; flex-wrap: wrap;">
                <button id="refreshBtn" class="lookup-button">Refresh List</button>
                <button id="logoutBtn" class="lookup-button" style="background-color:#c12c2c;">Logout</button>
            </div>
            <div id="adminMessage" style="text-align:center;margin-bottom:16px;"></div>
            <div id="registeredSongsContainer" class="registration-wrapper"></div>
        </div>
    </main>

    <script>
        const API_BASE = window.location.origin.startsWith('file:') ? 'http://127.0.0.1:5000' : window.location.origin;
        const container = document.getElementById('registeredSongsContainer');
        const refreshBtn = document.getElementById('refreshBtn');
        const logoutBtn = document.getElementById('logoutBtn');
        const adminMessage = document.getElementById('adminMessage');

        function getToken() {
            return localStorage.getItem('adminToken');
        }

        function redirectToLogin() {
            localStorage.removeItem('adminToken');
            window.location.href = 'admin_login.html';
        }

        async function loadRegisteredSongs() {
            const token = getToken();
            if (!token) {
                redirectToLogin();
                return;
            }

            container.innerHTML = '<p>Loading...</p>';
            adminMessage.textContent = '';

            try {
                const response = await fetch(`${API_BASE}/song/registered`, {
                    headers: {
                        'Authorization': `Bearer ${token}`
                    }
                });
                const result = await response.json();

                if (!response.ok) {
                    if (response.status === 401 || response.status === 403) {
                        redirectToLogin();
                        return;
                    }
                    container.innerHTML = `<p class="registration-status error">${result.message || 'Failed to load registered songs.'}</p>`;
                    return;
                }

                const songs = result.songs || [];
                adminMessage.textContent = `Loaded ${result.count} registered song(s).`;

                if (!songs.length) {
                    container.innerHTML = '<p>No registered songs found.</p>';
                    return;
                }

                const formatList = (value) => Array.isArray(value) ? value.join(', ') : (value || 'N/A');
                container.innerHTML = songs.map(song => `
                    <div class="registration-card">
                        <h3>${song.songTitle}</h3>
                        <p><strong>Artist:</strong> ${formatList(song.artistNames || song.artistName)}</p>
                        <p><strong>Writer:</strong> ${formatList(song.writerNames || song.writerName)}</p>
                        <p><strong>Society:</strong> ${song.collectionSociety}</p>
                        <p><strong>CAE / IPI:</strong> ${song.caeIpi}</p>
                        <p><strong>ISRC:</strong> ${song.isrc}</p>
                        <p><strong>Publisher:</strong> ${song.publisher || 'N/A'}</p>
                        <p><strong>Registered at:</strong> ${new Date(song.registered_at * 1000).toLocaleString()}</p>
                    </div>
                `).join('');
            } catch (error) {
                container.innerHTML = '<p class="registration-status error">Unable to contact the backend.</p>';
                console.error(error);
            }
        }

        refreshBtn.addEventListener('click', loadRegisteredSongs);
        logoutBtn.addEventListener('click', async function () {
            const token = getToken();
            if (token) {
                await fetch(`${API_BASE}/admin/logout`, {
                    method: 'POST',
                    headers: {
                        'Authorization': `Bearer ${token}`
                    }
                });
            }
            redirectToLogin();
        });
        loadRegisteredSongs();
    </script>
</body>
</html>





<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Admin Login | Music Smart</title>
    <link rel="stylesheet" type="text/css" href="css/main.css">
</head>
<body>
    <header>
        <div id="Logo">
            <img src="img/blochchain-music-smart.jpeg" alt="Music Smart Logo">
            <h2>Admin Login</h2>
        </div>
    </header>

    <main class="page-center">
        <div class="login-container">
            <h2>Admin Panel Login</h2>
            <form id="adminLoginForm">
                <div class="registration-row">
                    <label for="adminUsername">Username</label>
                    <input id="adminUsername" type="text" placeholder="Admin username" required>
                </div>
                <div class="registration-row">
                    <label for="adminPassword">Password</label>
                    <input id="adminPassword" type="password" placeholder="Admin password" required>
                </div>
                <button type="submit">Sign In</button>
                <p id="adminLoginStatus" class="registration-status"></p>
            </form>
            <p>If you already have a token, <a href="admin_panel.html">go to admin panel</a>.</p>
        </div>
    </main>

    <script>
        const API_BASE = window.location.origin.startsWith('file:') ? 'http://127.0.0.1:5000' : window.location.origin;
        const adminLoginForm = document.getElementById('adminLoginForm');
        const status = document.getElementById('adminLoginStatus');

        adminLoginForm.addEventListener('submit', async function (event) {
            event.preventDefault();
            const username = document.getElementById('adminUsername').value.trim();
            const password = document.getElementById('adminPassword').value.trim();

            if (!username || !password) {
                status.textContent = 'Please enter both username and password.';
                status.className = 'registration-status error';
                return;
            }

            try {
                const response = await fetch(`${API_BASE}/admin/login`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ username, password })
                });

                const data = await response.json();
                if (!response.ok) {
                    status.textContent = data.message || 'Login failed.';
                    status.className = 'registration-status error';
                    return;
                }

                localStorage.setItem('adminToken', data.admin_token);
                window.location.href = 'admin_panel.html';
            } catch (error) {
                status.textContent = 'Unable to login. Please try again later.';
                status.className = 'registration-status error';
                console.error('Admin login error:', error);
            }
        });
    </script>
</body>
</html>



# Node.js
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
package-lock.json

# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
.Python
env/
venv/
ENV/
env.bak/
venv.bak/
.env
.env.*
.venv
pip-log.txt
pip-delete-this-directory.txt

# OS generated files
.DS_Store
Thumbs.db
ehthumbs.db
Desktop.ini
Icon?
.Spotlight-V100
.Trashes

# VS Code
.vscode/

# Logs
logs/
*.log
debug.log
error.log

# Misc
*.swp
*.swo
*.bak
*.tmp
*.orig




const { ethers } = require("hardhat");

async function setupInvestmentTokens() {
  const contractAddress = "0xYourDeployedContractAddress"; // Replace with actual address
  const SmartMusic = await ethers.getContractAt("SmartMusic", contractAddress);

  // Create investment tokens for songs
  const tokenNames = ["BLND", "WMS"]; // Blinding Lights, Watermelon Sugar
  const tokenSymbols = ["BLND", "WMS"];

  for (let i = 1; i <= 2; i++) {
    const tx = await SmartMusic.createInvestmentToken(i, tokenNames[i-1], tokenSymbols[i-1]);
    await tx.wait();
    console.log(`Created investment token for song ${i}`);
  }
}

setupInvestmentTokens().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});




const { ethers } = require("hardhat");

async function main() {
  const SmartMusic = await ethers.getContractFactory("SmartMusic");
  const smartMusic = await SmartMusic.deploy();

  await smartMusic.waitForDeployment();

  console.log("SmartMusic deployed to:", await smartMusic.getAddress());

  // Add some sample songs from Spotify
  const songs = [
    {
      title: "Blinding Lights",
      artist: "The Weeknd",
      spotifyId: "0VjIjW4GlUZAMYd2vXMi3b",
      downloadPrice: ethers.parseEther("0.01"),
      fullRightsPrice: ethers.parseEther("1000")
    },
    {
      title: "Watermelon Sugar",
      artist: "Harry Styles",
      spotifyId: "6UelLqGlWMcVH1E5cEiUk",
      downloadPrice: ethers.parseEther("0.01"),
      fullRightsPrice: ethers.parseEther("800")
    }
  ];

  for (const song of songs) {
    const tx = await smartMusic.addSongFromSpotify(
      song.title,
      song.artist,
      song.spotifyId,
      song.downloadPrice,
      song.fullRightsPrice
    );
    await tx.wait();
    console.log(`Added song: ${song.title}`);
  }
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});



/* Styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    background-color: #ffffff;
    padding-top: 120px; 
    color: #000;
}


header {
    position: fixed;
    top: 0;
    width: 100%;
    background-color: #ffffff;
    padding: 15px 30px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    z-index: 1000;
    flex-wrap: wrap;
}

#Logo {
    display: flex;
    align-items: center;
}

#Logo img {
    width: 100px;
    height: auto;
    margin-right: 15px;
}






nav ul {
    list-style: none;
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
    padding-left: 0;
}

nav ul li {
    list-style-type: none;
}

nav a {
    text-decoration: none;
    color: darkblue;
    font-weight: bold;
    transition: lightblue;
}

nav a:hover {
    color: lightblue;
}

header button {
    background-color: darkblue;
    color: #fff;
    border: none;
    padding: 10px 16px;
    border-radius: 4px;
    cursor: pointer;
    margin-left: 20px;
    transition: background-color 0.3s ease;
}

header button:hover {
    background-color: #737373;
}


#banner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 60px 30px;
    background-color: white; 
    flex-wrap: wrap;
    position: relative;
}

#br {
    flex: 1;
    padding: 20px;
    color: #fff; 
    text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.7); 
}

#br h3 {
    font-size: 2.5rem; 
    margin-bottom: 10px;
    font-weight: bold;
}

#br h4 {
    font-size: 1.8rem; 
    margin-bottom: 15px;
    font-weight: normal;
}

#br p {
    font-size: 1.1rem;
    line-height: 1;
    margin-bottom: 20px;
    font-weight: normal;
}

#br button {
    margin-right: 10px;
    padding: 10px 16px;
    border: none;
    border-radius: 4px;
    background-color: darkblue; 
    color: #fff;
    cursor: pointer;
    transition: background-color 0.3s ease;
    font-size: 1rem;
}

#br button:hover {
    background-color: darkblue; 
}

#bpic img {
    width: 200px;
    height: auto;
    align-items: center;
    border-radius: 8px;
    object-fit: cover
}





#banner::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: white; 
    z-index: -1;
}

#br p {
    font-size: 1.1rem;
    line-height: 1.8;
    margin-bottom: 20px;
    font-weight: normal;
    color: #000000; 
}



@media screen and (max-width: 768px) {
    #banner {
        flex-direction: column;
        align-items: center;
        text-align: center;
        text-decoration-color: #000;
    }

    #br {
        padding: 20px;
    }

    #bpic {
        margin-top: 20px;
    }

    #bpic img {
        width: 200px;
        height: auto;
    }
}

/* Spotify Search Section */
.search-section {
    background-color: #f8f9fa;
    border-radius: 10px;
    padding: 30px;
    margin: 30px auto;
    max-width: 900px;
    text-align: center;
}

.search-section h2 {
    margin-bottom: 20px;
}

.search-container {
    justify-content: center;
    align-items: center;
}

.search-container input {
    max-width: 480px;
}

.search-container {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

.search-container input {
    flex: 1;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 5px;
    font-size: 16px;
}

.search-container button {
    padding: 10px 20px;
    background-color: #1db954;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
}

.search-container button:hover {
    background-color: #1aa34a;
}

.registration-section {
    background-color: #f5f7ff;
    border-radius: 12px;
    padding: 30px;
    margin: 30px auto;
    max-width: 1000px;
}

.registration-section h2 {
    text-align: center;
    margin-bottom: 25px;
    color: #0b3c5d;
}

.registration-wrapper {
    display: grid;
    grid-template-columns: 1.3fr 0.9fr;
    gap: 25px;
}

.registration-card {
    background-color: white;
    border: 1px solid #dfe4ff;
    border-radius: 14px;
    padding: 25px;
    box-shadow: 0 8px 20px rgba(14, 35, 83, 0.05);
}

.registration-card.registration-info {
    background-color: #eef3ff;
}

.registration-card h3 {
    margin-bottom: 18px;
    color: #0b3c5d;
}

.registration-row {
    display: grid;
    gap: 8px;
    margin-bottom: 18px;
}

.registration-row label {
    font-weight: 700;
    color: #1a325d;
}

.registration-row input,
.registration-row select {
    width: 100%;
    padding: 12px;
    border: 1px solid #cfd8ff;
    border-radius: 8px;
    font-size: 0.98rem;
    background-color: white;
}

.registration-card button {
    width: 100%;
    padding: 14px;
    background-color: #0b3c5d;
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 1rem;
    cursor: pointer;
    transition: background-color 0.25s ease;
}

.registration-card button:hover {
    background-color: #052a47;
}

.lookup-action {
    text-align: center;
    margin-top: 20px;
}

.lookup-button {
    display: inline-block;
    padding: 14px 24px;
    background-color: #0b3c5d;
    color: white;
    border-radius: 10px;
    text-decoration: none;
    font-weight: 700;
    transition: background-color 0.25s ease;
}

.lookup-button:hover {
    background-color: #052a47;
}

.registration-card ul {
    list-style: disc inside;
    line-height: 1.7;
    color: #33405b;
}

.registration-status {
    margin-top: 15px;
    font-weight: 600;
}

.registration-status.success {
    color: #1a7e2f;
}

.registration-status.error {
    color: #c12c2c;
}

@media (max-width: 900px) {
    .registration-wrapper {
        grid-template-columns: 1fr;
    }
}

.track-result {
    background: white;
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 15px;
    margin: 10px 0;
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.track-result h3 {
    color: #333;
}

.track-result audio {
    width: 100%;
    max-width: 300px;
}

.track-result button {
    background-color: #007bff;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    align-self: flex-start;
}

.track-result button:hover {
    background-color: #0056b3;
}

/* Analysis Page Styles */
#sales-analysis, #streaming-trends, #blockchain-analysis {
    margin: 40px auto;
    max-width: 1200px;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(420px, 1fr));
    gap: 24px;
}

#sales-analysis h2, #streaming-trends h2, #blockchain-analysis h2 {
    color: #333;
    font-size: 2rem;
    margin-bottom: 20px;
    text-align: center;
}

.card {
    background: white;
    border-radius: 10px;
    padding: 24px;
    margin: 0;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    transition: transform 0.2s;
    overflow-wrap: anywhere;
    word-break: break-word;
}

.card:hover {
    transform: translateY(-2px);
}

.card h3 {
    color: #007bff;
    margin-bottom: 10px;
    font-size: 1.3rem;
}

.card p {
    margin: 8px 0;
    color: #666;
}

.card ul {
    list-style: none;
    padding: 0;
}

.card ul li {
    padding: 5px 0;
    border-bottom: 1px solid #eee;
}

.card button {
    background-color: #28a745;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 5px;
    cursor: pointer;
    margin-top: 10px;
    transition: background-color 0.2s;
}

.card button:hover {
    background-color: #218838;
}

@media (max-width: 1023px) {
    #sales-analysis, #streaming-trends, #blockchain-analysis {
        grid-template-columns: 1fr;
    }
}

/* Blockchain analysis specific styles */
#blockchain-analysis {
    background-color: #f8f9fa;
    padding: 40px 20px;
    border-radius: 15px;
}

#blockchain-analysis h2 {
    color: #007bff;
}

#tx-types p {
    display: inline-block;
    margin: 5px 10px 5px 0;
    padding: 5px 10px;
    background-color: #e9ecef;
    border-radius: 15px;
    font-size: 0.9rem;
}
 




@media screen and (max-width: 768px) {
    nav ul {
        flex-direction: column;
        gap: 10px;
    }

    header {
        flex-direction: column;
        align-items: flex-start;
    }

    #banner {
        flex-direction: column;
        align-items: center;
        text-align: center;
    }

    #bpic {
        margin-top: 20px;
    }

 
}





#sales-analysis,
#streaming-trends {
    padding: 40px;
    background: black;
    color: white;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}


#sales-analysis h2,
#streaming-trends h2 {
    font-size: 28px;
    margin-bottom: 25px;
    border-left: 5px solid lightblue;
    padding-left: 10px;
    color: white;
}


.card {
    background: darkblue;
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 0 10px lightblue;
    transition: 0.3s ease;
}


.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 0 20px lightblue;
}


.card h3 {
    font-size: 20px;
    margin-bottom: 10px;
    color: white;
}


.card p {
    margin: 5px 0;
    font-size: 15px;
    color: lightblue;
}


.card ul {
    padding-left: 20px;
}

.card ul li {
    margin-bottom: 5px;
    font-size: 14px;
    color: white;
}



.card button {
    margin-top: 10px;
    padding: 8px 15px;
    border: none;
    border-radius: 20px;
    background: lightblue;
    color: black;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s ease;
}


.card button:hover {
    background: white;
    color: darkblue;
    transform: scale(1.05);
}


.card p:nth-child(3) {
    font-weight: bold;
    color: white;
}


@media (max-width: 768px) {
    #sales-analysis,
    #streaming-trends {
        padding: 20px;
    }

    #sales-analysis h2,
    #streaming-trends h2 {
        font-size: 22px;
    }
}





button {
    padding: 10px 20px;
    margin: 10px;
    background: lightblue;
    border: none;
    cursor: pointer;
}

  
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: #ffffff;
    color: #000000;
}

h2, h3 {
    color: darkblue;
}

p, ul li {
    color: #737373;
    line-height: 1.6;
} 











section {
    width: 60%; 
    margin: 50px auto; 
    padding: 30px;
    background-color: #fff; 
    border-radius: 8px; 
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1); 
    text-align: center; 
}


section ul {
    list-style-type: none; 
    padding-left: 0;
    margin-bottom: 20px;
}

section li {
    margin-bottom: 10px;
    font-size: 1.1rem; 
}


section button {
    background-color: darkblue; 
    color: white;
    border: none;
    padding: 12px 24px;
    font-size: 1rem;
    cursor: pointer;
    border-radius: 4px;
    transition: background-color 0.3s ease;
}

section button:hover {
    background-color: lightskyblue; 
}





    .page-center {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: calc(100vh - 140px);
      padding: 40px 20px;
      box-sizing: border-box;
    }

    .login-container {
      background-color: white;
      padding: 40px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.3);
      width: auto;
      max-width: 1000px;
      margin: 0 auto;
    }

    .auth-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 30px;
      align-items: start;
    }

    .auth-toggle {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-bottom: 25px;
    }

    .auth-toggle button {
      flex: 1;
      min-width: 140px;
      padding: 12px 18px;
      background-color: #f4f6ff;
      border: 1px solid #d1d9ff;
      border-radius: 10px;
      cursor: pointer;
      color: #0b3c5d;
      font-weight: 700;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }

    .auth-toggle button.active,
    .auth-toggle button:hover {
      background-color: #0b3c5d;
      color: #f8f9ff;
      border-color: #052a47;
    }

    .auth-card {
      background-color: #f8f9ff;
      padding: 30px;
      border-radius: 12px;
      border: 1px solid #e0e7ff;
      display: none;
    }

    .auth-card.active {
      display: block;
    }

    .auth-card h2 {
      text-align: center;
      color: #0b3c5d;
      margin-bottom: 20px;
    }

    .login-container input[type="text"],
    .login-container input[type="password"],
    .login-container input[type="email"] {
      width: 100%;
      padding: 12px;
      margin: 10px 0;
      border: 1px solid #ccc;
      border-radius: 8px;
    }

    .login-container button {
      width: 100%;
      padding: 12px;
      background-color: #0b3c5d;
      border: none;
      border-radius: 8px;
      color: #f8f9ff;
      font-weight: bold;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }

    .login-container button:hover {
      background-color: #052a47;
    }

    .login-container p {
      text-align: center;
      color: #737373;
      font-size: 0.95em;
      margin-top: 25px;
    }

    @media (max-width: 900px) {
      .auth-grid {
        grid-template-columns: 1fr;
      }
    }


  
   

    .logout-container {
      background-color: white;
      padding: 30px;
      align-items: center;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 0 10px rgba(0,0,0,0.3);
      width: 300px;
      margin: 0 auto;
    }

    .logout-container h2 {
      color: #000;
      margin-bottom: 20px;
    }

    .logout-container button {
      padding: 10px 20px;
      background-color: darkblue;
      border: none;
      border-radius: 5px;
      color: lightskyblue;
      font-weight: bold;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }

    .logout-container button:hover {
      background-color: whitesmoke;
    }

    .logout-container p {
      color: #737373;
      margin-top: 10px;
      font-size: 0.9em;
    }


.spotify-section {
    background-color: #001f4d; 
    color: #ffffff; 
    padding: 2rem;
    text-align: center;
    font-family: Arial, sans-serif;
    max-width: 520px;
    margin: 2rem auto;
    border-radius: 12px;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.6);  
}



.spotify-section h2 {
    color: #00bfff; 
    margin-bottom: 1.5rem;
}



.spotify-container {
    display: flex;
    justify-content: center;
    margin-bottom: 2rem;
}

.spotify-iframe {
    border-radius: 12px;
    border: 2px solid #00bfff;
    width: 300px;
    max-width: 100%;
    height: 380px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
}



.invest-section {
    background-color: #002966; 
    padding: 1.5rem;
    border-radius: 12px;
    border: 2px solid #00bfff;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
}



.invest-section p {
    margin: 0;
    color: #ffffff;
}


.invest-section input {
    padding: 0.7rem;
    border-radius: 8px;
    border: 2px solid #00bfff;
    background-color: #001f4d;
    color: #ffffff;
    text-align: center;
    width: 80%;
    max-width: 250px;
}

.invest-section input::placeholder {
    color: #b3dfff; 
}


.invest-section button {
    background-color: #00bfff;
    color: #001f4d; 
    border: none;
    padding: 0.7rem 1.4rem;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.3s ease;
}



.invest-section button:hover {
    background-color: #ffffff;
    color: #001f4d;
    border: 2px solid #00bfff;
}



#downloadLink {
    text-decoration: none;
}



#status {
    min-height: 1.2rem;
    font-weight: bold;
    color: #ffffff;
}

@media (max-width: 400px) {
    .spotify-iframe {
        width: 90%;
        height: auto;
    }

    .invest-section input {
        width: 90%;
    }
}

footer {
    align-content: center;
    background-color: #000;
    color: darkblue;
    padding: 40px 30px;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
}

.footer1 img {
    width: 150px;
    height: auto;
    margin-bottom: 15px;
}

.footer1 p,
.footer1 h2 {
    margin-bottom: 10px;
}

#Lsocial a img {
    width: 25px;
    height: 25px;
    margin-right: 10px;
    transition: transform 0.3s ease;
}

#Lsocial a img:hover {
    transform: scale(1.2);
}

footer {
    flex-direction: column;
    align-items: center;
    text-align: center;
}

#Lsocial {
    margin-top: 20px;
}



// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract SongToken is ERC20, Ownable {
    constructor(string memory name, string memory symbol, address creator) ERC20(name, symbol) Ownable(creator) {
        _mint(creator, 1000000 * 10**decimals()); // 1M tokens initially to creator
    }
}

contract SmartMusic is Ownable {

    struct Song {
        uint id;
        string title;
        string artist;
        string spotifyId;
        address owner;
        uint downloadPrice;
        uint fullRightsPrice;
        address investmentToken;
        bool exists;
    }

    mapping(uint => Song) public songs;
    mapping(address => mapping(uint => bool)) public downloadRights; // user => songId => hasDownloadRight
    uint public nextSongId = 1;

    event SongAdded(uint indexed songId, string title, address indexed owner);
    event DownloadPurchased(uint indexed songId, address indexed buyer);
    event InvestmentMade(uint indexed songId, address indexed investor, uint amount);
    event RightsPurchased(uint indexed songId, address indexed newOwner);

    constructor() Ownable(msg.sender) {}

    function addSongFromSpotify(
        string memory _title,
        string memory _artist,
        string memory _spotifyId,
        uint _downloadPrice,
        uint _fullRightsPrice
    ) public onlyOwner {
        uint songId = nextSongId++;
        songs[songId] = Song({
            id: songId,
            title: _title,
            artist: _artist,
            spotifyId: _spotifyId,
            owner: msg.sender,
            downloadPrice: _downloadPrice,
            fullRightsPrice: _fullRightsPrice,
            investmentToken: address(0),
            exists: true
        });

        emit SongAdded(songId, _title, msg.sender);
    }

    function createInvestmentToken(uint _songId, string memory _tokenName, string memory _tokenSymbol) public {
        require(songs[_songId].exists, "Song does not exist");
        require(songs[_songId].owner == msg.sender, "Only owner can create investment token");
        require(songs[_songId].investmentToken == address(0), "Investment token already exists");

        SongToken token = new SongToken(_tokenName, _tokenSymbol, msg.sender);
        songs[_songId].investmentToken = address(token);
    }

    function buyDownloadRights(uint _songId) public payable {
        Song memory song = songs[_songId];
        require(song.exists, "Song does not exist");
        require(msg.value >= song.downloadPrice, "Not enough AVAX");
        require(!downloadRights[msg.sender][_songId], "Already owns download rights");

        payable(song.owner).transfer(msg.value);
        downloadRights[msg.sender][_songId] = true;

        emit DownloadPurchased(_songId, msg.sender);
    }

    function investInSong(uint _songId, uint _tokenAmount) public payable {
        Song memory song = songs[_songId];
        require(song.exists, "Song does not exist");
        require(song.investmentToken != address(0), "Investment token not created");
        require(msg.value >= _tokenAmount * 10**18, "Not enough AVAX for investment"); // 1 AVAX per token

        SongToken token = SongToken(song.investmentToken);
        require(token.balanceOf(song.owner) >= _tokenAmount, "Not enough tokens available");

        payable(song.owner).transfer(msg.value);
        token.transferFrom(song.owner, msg.sender, _tokenAmount);

        emit InvestmentMade(_songId, msg.sender, _tokenAmount);
    }

    function buyFullRights(uint _songId) public payable {
        Song memory song = songs[_songId];
        require(song.exists, "Song does not exist");
        require(msg.value >= song.fullRightsPrice, "Not enough AVAX");

        payable(song.owner).transfer(msg.value);
        songs[_songId].owner = msg.sender;

        emit RightsPurchased(_songId, msg.sender);
    }

    function getSong(uint _songId) public view returns (
        uint id,
        string memory title,
        string memory artist,
        string memory spotifyId,
        address owner,
        uint downloadPrice,
        uint fullRightsPrice,
        address investmentToken,
        bool exists
    ) {
        Song memory song = songs[_songId];
        return (
            song.id,
            song.title,
            song.artist,
            song.spotifyId,
            song.owner,
            song.downloadPrice,
            song.fullRightsPrice,
            song.investmentToken,
            song.exists
        );
    }

    function hasDownloadRights(address _user, uint _songId) public view returns (bool) {
        return downloadRights[_user][_songId];
    }
}

















    














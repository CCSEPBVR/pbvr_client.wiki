# pbvr_client

## Build Instructions (Mac )

### Dependencies


#### GLEW
    brew install glew
    brew info glew
    export GLEW_DIR= (glew install directory info from above)

#### KVS
Checkout and build KVS 2.9.0.pbvr from https://github.com/CCSEPBVR/KVS
Do not enable SupportQt in kvs.conf

    #Checkout KVS
    git clone https://github.com/CCSEPBVR/KVS.git
    cd KVS
    git checkout release-v2.9.0.pbvr

    #Build release version
    export KVS_DIR=~/KVS_2.9.0.pbvr.release                  # It is ok to chose another directory or name, 
                                                             # but you need to remember where it was.
    export PATH=$KVS_DIR/bin:$PATH
    make clean
    make -j8
    make install

    #Build debug version   (OPTIONAL)
    export KVS_DIR=~/KVS_2.9.0.pbvr.debug                   # It is ok to chose another directory, 
                                                            #but you need to remember where it was.
    export DEBUG=1
    make clean
    make -j8
    make install       

    # Verify KVS installation
    cd Example/Visualization/ParticleBasedRenderer
    kvsmake -G
    kvsmake
    ./ParticleBasedRenderer
    Check out simple_example from pbvr_client.


### Command line build of PBVR QtClient for client server

    #Checkout pbvr
    git clone https://github.com/CCSEPBVR/pbvr_client.git 
    cd pbvr_client
    git checkout release-14                                         # Or select alternative release
    
    #Command line build  (OPTIONAL)
    mkdir build-14.1.release
    cd build-14.1.release
    qmake ../QtClient DEFINES+=CS_MODE
    make qmake_all
    make -j
   
    #Run pbvr client server
    App/pbvr_client.app/Contents/MacOS/pbvr_client -S m -vin ./case.pfi -shading P,0.6,0.6,0.6,30.


### Command line build of PBVR QtClient for Insitu 

    #Checkout pbvr
    git clone https://github.com/CCSEPBVR/pbvr_client.git           # You can skip this if you already cloned
    cd pbvr_client
    git checkout is_pbvr_gpu                                         
    
    #Command line build  (OPTIONAL)
    mkdir build-14.1.release
    cd build-14.1.release
    qmake ../QtClient DEFINES+=IS_MODE
    make qmake_all
    make -j
   
    #Run pbvr client server
    App/pbvr_client.app/Contents/MacOS/pbvr_client 
    
  
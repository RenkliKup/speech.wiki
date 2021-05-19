1.Test
***
Test Loss > 1.0789993834112064

Test Accuracy > 0.7849417924880981

Train Loss > 0.3309821808451165

Train Accuracy > 0.8983745574951172

Bacth Size > 256

Optimizer > Adam

Learning Rate > 0.001

Model

***

self.feature = nn.Sequential(
            nn.Conv2d(1, 32, kernel_size=3, stride=1, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=3, stride=2),
            
            nn.Conv2d(32, 64, kernel_size=3, stride=1, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=3, stride=2),
            
            nn.Conv2d(64, 128, kernel_size=3, stride=1, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=3, stride=2),
        )
        
        self.classifier = nn.Sequential(
            nn.Linear(5760, 128),
            nn.ReLU(),
            nn.Linear(128, 30)
        )

2.Test
***
Test Loss > 1.0799667656388603

Test Accuracy > 0.800887405872345

Train Loss > 0.27094701675236166

Train Accuracy > 0.921492874622345

Bacth Size > 256

Optimizer > Adam

Learning Rate > 0.001

Model

***

 self.feature = nn.Sequential(
 
        nn.Conv2d(1, 64, kernel_size=3, stride=1, padding=1), 

        nn.ReLU(),
 
        nn.MaxPool2d(kernel_size=3, stride=2),

        nn.Conv2d(64, 128, kernel_size=3, stride=1, padding=1),

        nn.ReLU(),

        nn.MaxPool2d(kernel_size=3, stride=2),

        nn.Conv2d(128, 256, kernel_size=3, stride=1, padding=1),

        nn.ReLU(),

        nn.MaxPool2d(kernel_size=3, stride=2),

    )
    
        self.classifier = nn.Sequential(
        nn.Linear(11520, 128),
        nn.ReLU(),
        nn.Linear(128, 30)
    )

3.Test
***
Test Loss > 0.8326816679114242 

Test Accuracy > 0.8326522707939148

Train Loss > 0.12287960324839511

Train Accuracy > 0.9633424878120422

Bacth Size > 64

Optimizer > Adam

Learning Rate > 0.001

embedding_dim>128

hidden_dim>1024

Model

***

 self.lstm = nn.LSTM(embedding_dim, hidden_dim, batch_first=True)



 self.model = nn.Sequential(nn.Linear(hidden_dim, 128),
                              nn.ReLU(),
                              nn.Linear(128,256),
                              nn.ReLU(),
                              nn.Linear(256,512),
                              nn.ReLU(),
                              nn.Linear(512,30),)
                              
4.Test
***
Test Loss > 1.5967253087953641

Test Accuracy > 0.6918661594390869

Train Loss > 0.26638371407821887

Train Accuracy > 0.9203968644142151

Bacth Size > 64

Kaggle score > 0.51809

Optimizer > Adam

Learning Rate > 0.001

embedding_dim>128

hidden_dim>1024

Model

***

 self.lstm = nn.LSTM(embedding_dim, hidden_dim, batch_first=True)



self.model = nn.Sequential(nn.Linear(hidden_dim, 512), 

                                   nn.ReLU(), 

                                   nn.Linear(512,256), 

                                   nn.ReLU(), 

                                   nn.Linear(256,128), 

                                   nn.ReLU(), 

                                   nn.Linear(128,30),)

5.Test
***
Test Loss > 3.4016876129770957

Test Accuracy > 0.03385872766375542

Train Loss > 3.4028644866495594

Train Accuracy > 0.03457310423254967

Bacth Size > 64

Kaggle score > None

Optimizer > Adam

Learning Rate > 0.01

embedding_dim>128

hidden_dim>1024

Model

***

 self.lstm = nn.LSTM(embedding_dim, hidden_dim, batch_first=True)



self.model = nn.Sequential(nn.Linear(hidden_dim, 512), 

                                   nn.ReLU(), 

                                   nn.Linear(512,256), 

                                   nn.ReLU(), 

                                   nn.Linear(256,128), 

                                   nn.ReLU(), 

                                   nn.Linear(128,30),)

6.Test
***
Test Loss > 2.145149384242687

Test Accuracy > 0.6350457668304443

Train Loss > 0.37935097548412927

Train Accuracy > 0.8887465596199036

Bacth Size > 64

Kaggle score > 0.47587

Optimizer > Adam

Learning Rate > 0.0001

embedding_dim>128

hidden_dim>1024

Model

***

 self.lstm = nn.LSTM(embedding_dim, hidden_dim, batch_first=True)



self.model = nn.Sequential(nn.Linear(hidden_dim, 512), 

                                   nn.ReLU(), 

                                   nn.Linear(512,256), 

                                   nn.ReLU(), 

                                   nn.Linear(256,128), 

                                   nn.ReLU(), 

                                   nn.Linear(128,30),)


7.Test
***
Test Loss > 3.4016012701456546

Test Accuracy > 0.03356684371829033

Train Loss > 3.4011603823538357

Train Accuracy > 0.03423541039228439

Bacth Size > 64

Kaggle score > none

Optimizer > SGD

Learning Rate > 0.001

embedding_dim>128

hidden_dim>1024

Model

***

 self.lstm = nn.LSTM(embedding_dim, hidden_dim, batch_first=True)



self.model = nn.Sequential(nn.Linear(hidden_dim, 512), 

                                   nn.ReLU(), 

                                   nn.Linear(512,256), 

                                   nn.ReLU(), 

                                   nn.Linear(256,128), 

                                   nn.ReLU(), 

                                   nn.Linear(128,30),)
                
                
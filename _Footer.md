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
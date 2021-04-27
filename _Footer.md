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
    
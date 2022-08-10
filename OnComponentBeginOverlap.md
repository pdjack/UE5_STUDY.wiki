- Actor 상속받아서  C++ Class (TriggerPad)를 만들고
- UBoxComponent 생성

TriggerPad.h
```
public:
UPROPERTY(VisibleAnywhere)
	UBoxComponent* TriggerPad;
```
TriggerPad.cpp 생성자
```
TriggerPad = CreateDefaultSubobject<UBoxComponent>(TEXT("TriggerPad"));
```
- C++ 클래스 기반 Blueprint 클래스를 만들어서 StaticMesh 설정

- Generate Overlap 체크
![image](https://user-images.githubusercontent.com/29656900/183886347-c5482e60-b63a-4be2-934f-9ffac39ccfd7.png)

TriggerPad.h
```
private:

	UPROPERTY(VisibleAnywhere)
	UBoxComponent* TriggerPad;

	UFUNCTION()
	void OnOverlapBegin(class UPrimitiveComponent* OverlappedComp, class AActor* OtherActor, class UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);

```
TriggerPad.cpp
```
// Sets default values
ATriggerPad::ATriggerPad()
{
 	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

	TriggerPad = CreateDefaultSubobject<UBoxComponent>(TEXT("TriggerPad"));
	TriggerPad->OnComponentBeginOverlap.AddDynamic(this, &ATriggerPad::OnOverlapBegin);

	RootComponent = TriggerPad;
}

void ATriggerPad::OnOverlapBegin(class UPrimitiveComponent* OverlappedComp, class AActor* OtherActor, class UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)
{
	UE_LOG(LogTemp, Warning, TEXT("OnOverlapBegin"));
}
```
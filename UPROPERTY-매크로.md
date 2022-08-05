# 멤버 변수의 권한은 UPROPERTY 매크로를 통해서 지정할 수 있습니다.

 ## 접근 권한
 - BlueprintReadWrite :  블루프린트 로직에서 해당 멤버 변수에 읽기쓰기를 할 수 있는지 설정합니다.
 - BlueprintReadOnly : 블루프린트 로직에서 해당 멤버 변수에 읽기를 할 수 있는지 설정합니다.
   -ex) UPROPERTY(BlueprintReadWrite)UPROPERTY(BlueprintReadOnly)

## UI 권한
 - EditDefaultsOnly : 인스턴스가 공통으로 가져야 할 값의 편집이 가능하도록 설정합니다.
 - EditInstanceOnly : 인스턴스 별로 다르게 있어야 할 값의 편집이 가능하도록 설정합니다.
 - EditAnywhere : 범용적으로 변경되는 값의 편집이 가능하도록 설정합니다.
 - VisibleDefaultsOnly : 설계화면에서만 보여질 값을 설정합니다.
 - VisibleInstanceOnly : 인스턴스에서만 보여질 값을 설정합니다.
 - VisibleAnywhere : 객체 레퍼런스 및 모든 화면에서 보여질 값을 설정합니다.ex) UPROPERTY(BlueprintReadOnly, VisibleAnywhere)UPROPERTY(BlueprintReadOnly, EditInstanceOnly)

출처: https://www.devoops.kr/4 [데브웁스:티스토리]
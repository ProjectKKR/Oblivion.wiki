* Inherit [IPointerClickHandler](http://docs.unity3d.com/ScriptReference/EventSystems.IPointerClickHandler.html) to use OnPointerClick

### void Start()
* 인벤토리 UI의 위치 초기값을 설정함

***

### void Update()
* opened flag와 time 값에 따라 인벤토리 UI의 위치를 옮김

***

### public virtual void OnPointerClick
* opened flag의 값을 toggle 시킴
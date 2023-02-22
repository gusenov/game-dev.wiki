# Template command

В каждой команде есть:

- получение реального объекта
- отметка измененных объектов флагом dirty
- отправка уведомлений о произошедшем изменении

Варианты имплементации:

[Template method pattern](https://en.wikipedia.org/wiki/Template_method_pattern)

```cpp
class AbstractCommand
{
public:
	AbstractCommand()
	{
	}

	void Execute(aContext)
	{
		BeginOfExecute();
		RealObject();
		DoExecute();
		MarkDirty();
		Notify();
		EndOfExecute();
	}

	void Unexecute(aContext)
	{
		BeginOfUnexecute();
		DoUnexecute();
		EndOfUnexecute();
	}

protected:
	virtual void BeginOfExecute() = 0;
	virtual void RealObject() = 0;
	virtual void DoExecute() = 0;
	virtual void MarkDirty() = 0;
	virtual void Notify() = 0;
	virtual void EndOfExecute() = 0;
}
```

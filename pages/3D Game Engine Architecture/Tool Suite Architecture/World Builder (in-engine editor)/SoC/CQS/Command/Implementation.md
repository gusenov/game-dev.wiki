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




# Команды как приказы

Команда - это сообщение (message). 
Как и event. 
Команда содержит только данные. 
Приказ, который надо выполнить. 
Кто его будет выполнять уже другая история.
Должен быть процессор, который получает эти сообщения и обрабатывает. 
При таком подходе процессор может накапливать сообщения и потом делать batch processing. 

С другой стороны есть смысл держать данные и код, который с ними работает в одном месте - классе команды.

Команда может применяться к Single Data. 
Но в логике обработки может быть например, проход по всей сцене. 
В целях оптимизации при реализации подхода SIMD этот проход следовало было делать один раз для всех команд. Например у процессора при обработке мог бы быть общий этап.

У команд можно добавить [шаблонный метод](https://ru.wikipedia.org/wiki/%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4_(%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD_%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F)) `BeforeApply`/`AfterApply` который бы исполнялся один раз для набора команд. Такой метод мог бы быть статическим.

```cpp
class AbstractInstruction
{
protected:
	virtual void BeginOfOperateOnSingleData() = 0;
	virtual void DoOperateOnSingleData() = 0;
	virtual void EndOfOperateOnSingleData() = 0;

	virtual void BeginOfOperateOnMultipleData() = 0;
	virtual void DoOperateOnMultipleData()
	{
		for ()
		{
			BeginOfOperateOnSingleData();
			DoOperateOnSingleData();
			EndOfOperateOnSingleData();
		}
	}
	virtual void EndOfOperateOnMultipleData() = 0;
}
```

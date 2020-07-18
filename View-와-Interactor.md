Welcome to the ActivityLogSample wiki!

> Interactor 를 분리한 View Controller의 구현 소개

> View Controller 구현

```swift
class ActivityDetailViewController: UITableViewController {
    var interactor: ActivityDetailInteractor?
    ...

    override func viewDidLoad() {
        ...
        interactor.send(.loadInitialData)
    }
        
    @objc
    func didTapPhoto(_ sender: UIImageView) {
         interactor.send(.pickPhoto)
    }
        
    @IBAction func didEditTitle(_ sender: UITextField) {
        interactor.send(.changeTitle(sender.text ?? ""))
    }
    
    @objc func didTapSave(_ sender: UIBarButtonItem) {
        interactor.send(.save)

        ...
    }
    
    func update(with model: Activity) {
        titleTextField.text = model.title

        if let photo = model.photo {
            photoView.image = photo
            photoView.contentMode = .scaleAspectFit
            
        } else {
            photoView.image = UIImage(systemName: "plus.square.fill")?
                .resizing(CGSize(width: 20, height: 20))
            photoView.contentMode = .center
        }
        ...
        
        saveButtonItem.isEnabled = model.isValidForSaving
    }
        
}
```

> Interactor 구현
```swift
class ActivityDetailInteractor {
    private weak var view: ActivityDetailView?
    var model = Activity()

    ...
    
    init(view: ActivityDetailView) {
        self.view = view
    }
    
    func send(_ action: ActivityDetailAction) {
        switch(action) {
        case .loadInitialData:
            present()
            
        case .changeTitle(let title):
            model.title = title
            present()
            
        case .pickPhoto:
            pickPhoto { image in
                guard let image = image else { return }
                model.photo = image
                model.colorScheme = computeAIColorSchemeFrom(image)
                present()
            }
        ...
        }
    }
    
    private func present() {
        view?.update(with: model)
    }

    ...
}
```
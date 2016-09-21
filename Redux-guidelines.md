# Redux

* не используем `bindActionCreators` при коннекте
* диспатчим экшены так `props.dispatch(someCreator(params))`
* один коннект на одну вьюху
* никаких коннектов и dispatch в shared компонентах (папка `src/components`)

# **Warning, this is deprecated! We will update this page soon.**

This page should be a small guide on HOWTO add a new GPU backend to our PLSSVM library.
It may miss some things that must be changed for a new GPU backend.

- [ ] Add a new CMakeLists.txt in its own subdirectory containing all logic for adding a new backend library and update the root CMakeLists.txt accordingly.
- [ ] Derive a new device_ptr class from gpu_device_ptr in its own namespace (see section: [Derive from the `gpu_device_ptr` class](#derive-from-the-gpu_device_ptr-class)) and add an explicit template instantiation.
- [ ] Derive a new csvm class from gpu_csvm in its own namespace (see section: [Derive from the `gpu_csvm` class](#derive-from-the-gpu_csvm-class)) and add an explicit template instantiation.
- [ ] Add a new backend_type to the enum class (and update all associated functions).
- [ ] Update the csvm_factory function.
- [ ] Add all necessary tests and update the documentation.

# Derive from the `gpu_device_ptr` class

A new `device_ptr` class must be defined in its own namespace. If the new backend has the name `xyz`, the namespace should be `plssvm::xyz::detail`.

```c++
namespace plssvm::xyz::detail {

template <typename T>
class device_ptr : public ::plssvm::detail::gpu_device_ptr<T, queue_t> {
    using base_type = ::plssvm::detail::gpu_device_ptr<T, queue_t>;

    // Be able to use base class member variables.
    using base_type::data_;
    using base_type::queue_;
    using base_type::size_;

  public:
    // Be able to use overloaded base class functions.
    using base_type::memcpy_to_device;
    using base_type::memcpy_to_host;
    using base_type::memset;

    // Make base class typedefs visible.
    using typename base_type::const_host_pointer_type;
    using typename base_type::device_pointer_type;
    using typename base_type::host_pointer_type;
    using typename base_type::queue_type;
    using typename base_type::size_type;
    using typename base_type::value_type;

    // note: all default or delete
    device_ptr() = default;
    device_ptr(const device_ptr &) = delete;
    device_ptr(device_ptr &&other) noexcept = default;
    device_ptr &operator=(const device_ptr &) = delete;
    device_ptr &operator=(device_ptr &&other) noexcept = default;

    // TODO IMPLEMEMT: construct a device buffer associated with the device
    device_ptr(size_type size, queue device);
    // TODO IMPLEMEMT: free a device buffer
    ~device_ptr();

    // TODO IMPLEMEMT: memset count values starting at position pos to value
    void memset(int value, size_type pos, size_type count) override;
    // TODO IMPLEMEMT: copy count values from data_to_copy starting at position pos to the device
    void memcpy_to_device(const_host_pointer_type data_to_copy, size_type pos, size_type count) override;
    // TODO IMPLEMEMT: copy count values from the device starting at position pos to the host memory buffer
    void memcpy_to_host(host_pointer_type buffer, size_type pos, size_type count) const override;
};

}
```

The type `queue_t` is the type of the command queue used to manage the device memory. For example, in CUDA it currently is a simple `int`.

# Derive from the `gpu_csvm` class

As with the new `device_ptr` class, a new `csvm` class must be defined in its own namespace. If the new backend has the name `xyz`, the namespace should be `plssvm::xyz`.

```c++
template <typename T>
class csvm : public ::plssvm::detail::gpu_csvm<T, device_ptr_t, queue_t> {
  protected:
    // protected for the test mock class
    using base_type = ::plssvm::detail::gpu_csvm<T, device_ptr_t, queue_t>;

    // Be able to use base class member variables.
    using base_type::coef0_;
    using base_type::cost_;
    using base_type::degree_;
    using base_type::gamma_;
    using base_type::kernel_;
    using base_type::num_data_points_;
    using base_type::num_features_;
    using base_type::print_info_;
    using base_type::QA_cost_;
    using base_type::target_;

    using base_type::data_d_;
    using base_type::data_last_d_;
    using base_type::devices_;
    using base_type::num_cols_;
    using base_type::num_rows_;

    using base_type::boundary_size_;
    using base_type::dept_;

  public:
    // Make base class typedefs visible.
    using typename base_type::real_type;
    using typename base_type::device_ptr_type;
    using typename base_type::queue_type;

   // TODO IMPLEMEMT: create a new csvm with the given parameters; see already implemented backends for more information
    explicit csvm(const parameter<T> &params);

    // TODO IMPLEMEMT: wait until all operations on the devices have finished
    ~csvm() override;

  protected:
    // TODO IMPLEMEMT: synchronize the given queue
    void device_synchronize(queue_type &queue) final;

    // TODO IMPLEMEMT: run the q_kernel on the available device
    void run_q_kernel(std::size_t device, const ::plssvm::detail::execution_range &range, device_ptr_type &q_d, std::size_t num_features) final;
    // TODO IMPLEMEMT:run the q_kernel on the available device
    void run_svm_kernel(std::size_t device, const ::plssvm::detail::execution_range &range, const device_ptr_type &q_d, device_ptr_type &r_d, const device_ptr_type &x_d, real_type add, std::size_t num_features) final;
    // TODO IMPLEMEMT: run the w_kernel on the available device
    void run_w_kernel(std::size_t device, const ::plssvm::detail::execution_range &range, device_ptr_type &w_d, const device_ptr_type &alpha_d, std::size_t num_features) final;
    // TODO IMPLEMEMT: run the predict_kernel on the available device
    void run_predict_kernel(const ::plssvm::detail::execution_range &range, device_ptr_type &out_d, const device_ptr_type &alpha_d, const device_ptr_type &point_d, std::size_t num_predict_points) final;
};
```

The `device_ptr_t` is the type of the previously implemented `device_ptr` class used to manage the device memory.
The type `queue_t` is the type of the command queue used to enqueue all operations.

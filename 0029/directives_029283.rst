.. file-id: 29283
.. generated: 2025-11-06T03:45:06.282904Z

Directive Stress Suite
======================

.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 240px
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. figure:: /images/fig_56.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_68.png
    :align: left
    :width: 240px

    Test only.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_79.png
    :align: right
    :width: 75%

    Test only.

.. separator: 2

.. figure:: /images/fig_86.png
    :align: center
    :width: 120px

    Sample caption.
.. figure:: /images/fig_32.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 10

.. figure:: /images/fig_12.png
    :align: center
    :width: 480px

    Demo figure.
.. code-block:: python

    print('hello')
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_83.png
    :align: right
    :width: 50%

    Performance case.

.. separator: 5

.. code-block:: python

    print('hello')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 50%
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 480px
.. code-block:: text

    console.log("hello")
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_15.png
    :align: right
    :width: 480px

    Test only.

.. separator: 3

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_84.png
    :align: right
    :width: 240px

    Performance case.
.. figure:: /images/fig_73.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 240px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. image:: 
    :unknown-opt: foo
    :width 240px

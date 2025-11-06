.. file-id: 62869
.. generated: 2025-11-06T03:45:12.983449Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. code-block:: python

    print('hello')
.. code-block:: json

    { "k": "v" }
.. code-block:: bash

    echo hello
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 75%

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello
.. code-block:: python

    print('hello')
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. figure:: /images/fig_99.png
    :align: left
    :width: 480px

    Sample caption.
.. code-block:: bash

    echo hello
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: example
    :align: center
    :width: 50%
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 75%
.. code-block:: bash

    echo hello
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 3

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 480px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_76.png
    :align: right
    :width: 480px

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 120px
.. figure:: /images/fig_55.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

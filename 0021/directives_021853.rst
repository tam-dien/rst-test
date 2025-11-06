.. file-id: 21853
.. generated: 2025-11-06T03:45:04.938347Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 50%
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_43.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/fig_51.png
    :align: center
    :width: 120px

    Test only.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_35.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_87.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: python

    print('hello')
.. note::

    Fusce nec tellus sed augue semper porta.
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. figure:: /images/fig_70.png
    :align: center
    :width: 75%

    Caption with *emphasis*.

.. separator: 10

.. figure:: /images/fig_75.png
    :align: left
    :width: 240px

    Sample caption.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_21.png
    :align: left
    :width: 480px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. figure:: /images/fig_68.png
    :align: left
    :width: 120px

    Performance case.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 75%
.. code-block:: bash

    echo hello
.. figure:: /images/fig_24.png
    :align: left
    :width: 75%

    Performance case.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
